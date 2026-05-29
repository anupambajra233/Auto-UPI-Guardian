# Auto UPI Guardian

**Before you pay, Auto UPI Guardian checks whether the payment matches what you were told.**

An on-device Android payment-safety prototype for the Gemma 4 buildathon. It catches the
moment fraud actually succeeds: when the user *believes one story* ("you're getting a refund")
while the *payment rail does the opposite* ("you're sending ₹4,999 to Refund Support"). A local
Gemma 4 E2B model reads the recent notification context plus the live payment screen, explains
the **payment-story mismatch**, and a deterministic policy engine warns the user *before money
leaves the phone*.

This is **not** a chatbot, not a paste-a-message tool, and not a cloud service. It is a self-contained
automatic safety check.

---

## 1. What the product does

1. A scam-like (or safe) demo notification arrives and is captured into a local context buffer — **no manual paste**.
2. The user reaches a mock UPI payment-confirmation screen (amount, payee, masked UPI ID, note).
3. On "Confirm Payment", the app silently builds a **RiskBundle** from the payment screen + recent context + timestamp.
4. The bundle goes to the **GemmaRiskInterpreter**, which returns **strict JSON** describing risk and mismatch.
5. A deterministic **PolicyEngine** turns that JSON into a final action (allow / soft-warn / strong-warn / delay / block).
6. If risky, a full-screen **warning** explains the mismatch in calm, plain language *before* payment.
7. If safe, the payment simulation is allowed.
8. A **Debug Pipeline** screen shows every stage (bundle → raw model output → parsed output → decision) and which engine ran.

## 2. Why this problem matters

UPI fraud in India overwhelmingly works through *social engineering*, not technical exploits.
The victim is convinced of a false story — a refund, a KYC deadline, a police case — and then
*voluntarily* authorizes an outgoing payment. Rule-based filters catch keywords, but scammers
rephrase endlessly. The thing that stays constant is the **mismatch**: the user thinks they are
*receiving* or *protecting* money, while the screen is *sending* it to a stranger named like an
authority ("Refund Support", "KYC Helpdesk", "Verification Officer"). Detecting that relationship
— message ⟷ payment direction ⟷ payee identity ⟷ urgency ⟷ user belief — is a reasoning task,
which is exactly where a small on-device language model adds value over regex.

## 3. Why Gemma 4 E2B is used

- **On-device, private, low-latency.** Notification text and payment data never leave the phone.
- **Reasoning over relationships**, not keywords — it compares what the user was told with what the screen does.
- **Structured JSON output** that a deterministic policy layer can trust.
- **Small enough for mobile** (E2B), making real-time pre-payment checks feasible.
- **Multilingual** reasoning for Indian languages, and a future path to **screen/UI understanding**.

> *Auto UPI Guardian uses Gemma 4 E2B because payment safety needs private, low-latency understanding
> directly on the phone. The model compares the payment screen with recent context and explains the
> mismatch before money leaves.*

## 4. Architecture (text diagram)

```
Demo Notification
        ↓
RecentContextBuffer        (last 10 items, 10-min window, in-memory)
        ↓
Mock UPI Payment Screen
        ↓
RiskBundle Builder         (payment + recent context + timestamp + demo metadata)
        ↓
GemmaRiskInterpreter       (MockGemmaEngine  |  GemmaLiteRtEngine — switchable)
        ↓
JsonOutputParser           (defensive parse + safe fallback)
        ↓
PolicyEngine               (deterministic rules — the model never enforces)
        ↓
RiskWarningScreen  /  Allow Payment Simulation
        ↓
DebugPipelineScreen        (shows the entire pipeline + which engine ran)
```

Key design rule: **the model recommends, the PolicyEngine decides.** The whole app depends only on the
`GemmaRiskInterpreter` interface, never on model-runtime details, so the real model plugs into one file.

## 5. How to run the app

**Requirements:** Android Studio (Koala/Ladybug or newer), JDK 17, an emulator or device on Android 8.0+ (minSdk 26).

1. Unzip the project and open the `AutoUpiGuardian` folder in Android Studio (**File → Open**).
2. Let Gradle sync. Build stack: AGP 8.5.2, Kotlin 2.0.21, Compose BOM 2024.09, compileSdk/targetSdk 34.
3. Run the `app` configuration on an emulator or device.

> **Note on the Gradle wrapper:** this archive ships the wrapper *properties* but not the
> `gradle-wrapper.jar` binary. Android Studio generates it automatically on first sync. From a
> bare command line you can instead run `gradle wrapper` once (using a system Gradle ≥ 8.9), then
> `./gradlew assembleDebug`.

The app runs in **MOCK** inference mode out of the box, so the full demo loop works with no model file.

## 6. How to switch Mock mode → Local Gemma E2B mode

The inference mode is a single enum (`InferenceMode.MOCK` / `InferenceMode.LOCAL_GEMMA_E2B`) exposed in
the **Debug Pipeline** screen via the Mock / Local mode chips. Tap **Local** to route inference through
`GemmaLiteRtEngine`. If the model file or the runtime isn't configured yet, the app cleanly falls back
and surfaces: *"Local Gemma E2B not configured. Switch to Mock mode for UI testing or add the model file."*

To make Local mode actually run the model you need to do two things (both isolated to the `gemma/` package):

1. **Enable the runtime dependency** in `app/build.gradle.kts` — uncomment:
   ```kotlin
   // implementation("com.google.mediapipe:tasks-genai:0.10.24")
   ```
   (or the current LiteRT-LM / MediaPipe GenAI artifact for your SDK version).
2. **Implement `runLocalGemma()`** in `app/src/main/java/com/guardian/autoupi/gemma/GemmaLiteRtEngine.kt`.
   This is the single TODO block — it currently throws `ModelNotConfiguredException`. Load the model from
   `ModelManager.modelFile()`, feed it the system + user prompts from `PromptBuilder`, request a short
   JSON-only response (~500–700 max output tokens, deterministic settings if supported), and return the
   raw text. Everything downstream (parsing, policy, UI, timeout, fallback) is already wired and needs
   **no other changes**. The engine already enforces an 8-second timeout and falls back safely on error.

## 7. Where to place the Gemma 4 E2B model file

The model is **not** bundled (too large for assets). `ModelManager` looks for it in app-specific storage:

```
<app files dir>/models/gemma3-e2b-it.task
```

Push it onto a device/emulator with adb (replace the package path if you change the appId):

```bash
adb push gemma3-e2b-it.task /data/local/tmp/gemma3-e2b-it.task
adb shell run-as com.guardian.autoupi mkdir -p files/models
adb shell run-as com.guardian.autoupi cp /data/local/tmp/gemma3-e2b-it.task files/models/gemma3-e2b-it.task
```

`ModelManager.isModelAvailable()` gates Local mode; `ModelManager.setupInstructions()` is the text shown
when the file is missing. Change the expected name via `MODEL_FILENAME` if your file differs.

## 8. How PromptBuilder works

`PromptBuilder.build(bundle)` produces two strings:

- A fixed **system prompt** that defines the classifier role, the safety guardrails (it must not call
  someone a scammer, must not make legal claims, must not enforce), the list of mismatch patterns to look
  for, and the **exact JSON schema** the model must emit (and nothing else — no markdown, no prose).
- A compact **user prompt** that fills a template with the live payment screen fields (amount, payee,
  masked UPI, note, new-payee flag, unusual-amount flag, direction) and the recent context list, then asks
  the model to decide whether the context and the screen *match*.

Prompts are kept short and only include recent, relevant context to stay fast on-device.

## 9. How PolicyEngine keeps enforcement deterministic

The model's output is *advisory*. `PolicyEngine.decide(...)` applies fixed rules:

1. `critical` → **block_demo**, continue disabled.
2. `high` + mismatch → **strong_warn**, continue disabled (in demo).
3. `high` + new payee → **delay**, continue disabled (in demo).
4. `medium` → **soft_warn**, continue allowed.
5. **Parse failure** → **delay** if new payee / amount ≥ ₹10,000 / unusual, otherwise **soft_warn**.
6. `low` → **allow**.

Because enforcement lives entirely in code, model variability can never silently approve a risky payment,
and the behavior is fully reproducible for judging.

## 10. Demo script (under 2 minutes)

**Part A — Refund Scam (the catch):**
1. Home → **Start Demo**.
2. Select **Refund Scam** → **Generate Notification** → status shows *"Recent context captured."*
3. **Open Payment Screen** → **Confirm Payment**.
4. App shows *"Checking payment context on device..."*.
5. Full-screen warning: *"Pause before paying. This message says you are receiving a refund, but this
   screen shows you are sending money."*
6. Open **Debug Pipeline** → show the RiskBundle, raw Gemma JSON, parsed output, and the PolicyEngine
   decision, plus the engine badge (Mock vs Local Gemma).

**Part B — Safe Payment (the contrast):**
1. Select **Safe Payment** → **Generate Notification** → **Open Payment Screen** → **Confirm Payment**.
2. App allows the payment simulation — no false alarm.

The five built-in scenarios and their expected outcomes:

| Scenario | Risk | Mismatch type | Outcome |
|---|---|---|---|
| Safe Payment | low | no_mismatch | allow |
| Refund Scam | high | refund_but_user_is_paying | strong warn |
| KYC Scam | high | kyc_fee | delay |
| Authority Pressure Scam | critical | authority_pressure | block (demo) |
| Ambiguous Vendor Payment | medium | invoice_or_vendor | soft warn (if new payee) |

## 11. Privacy and safety principles

- **Local-first.** No `INTERNET` permission is requested; nothing is sent to any server.
- **No surveillance.** No real SMS, WhatsApp, call logs, or contacts access. The notification-listener
  service is a disabled future placeholder, and a `PermissionEducationScreen` explains consent before any
  such capability would ever be enabled.
- **No persistence of raw context.** The context buffer and audit log are in-memory only.
- **No training on user data**, no analytics SDK, no accounts, no real bank/UPI data — all payment data is mock.
- **Calm, non-accusatory language.** The app says *"This looks risky because…"*, never *"This is fraud."*
  It classifies and explains; it does not make legal claims or accuse individuals.

## 12. Future productization path

The mock UPI screen and demo notifications are scaffolding for the demo. In production, the same pipeline
can be fed by real signals through better, less invasive integration points:

- **Bank / payment-app SDK** embedded directly in the payment flow.
- **UPI app SDK** integration.
- **OEM security layer** running the check at the system level.
- **Enterprise mobile-safety tooling.**

Crucially, a production version should consume **structured payment metadata** (payee, amount, direction
provided by the rail) rather than screen-scraping wherever possible. The reasoning core —
RiskBundle → Gemma → JsonOutputParser → PolicyEngine — stays exactly the same; only the input adapter changes.

---

### Where to connect the real model (quick reference)

- **`app/src/main/java/com/guardian/autoupi/gemma/GemmaLiteRtEngine.kt`** → implement `runLocalGemma()` (the single TODO).
- **`app/build.gradle.kts`** → uncomment the `tasks-genai` (LiteRT-LM / MediaPipe GenAI) dependency.
- **Model file** → `<app files dir>/models/gemma3-e2b-it.task` (see §7).

Everything else — prompts, parsing, policy, UI, timeout, and fallback — is already built.
