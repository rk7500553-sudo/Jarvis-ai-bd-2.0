# PROJECT_STATE

- **Project:** JARVIS AI
- **Objective:** Native Android voice assistant (Bengali/English) that splits complex commands into
  tasks and executes them sequentially with confirmation, verification and recovery.
- **Phase:** Checkpoint 6 — Phases 2, 3, wake word, 4 (online AI) code written. Build NOT yet verified.
- **User:** beginner, Android phone only (iQOO Z11 Turbo, Android 16, 12GB). Builds via GitHub Actions.

## Architecture (package com.jarvis.ai)
- `MainActivity` → `ui/Navigation.kt` (`JarvisRoot`): Scaffold + bottom bar + simple back stack
  (no navigation library). 8 screens in `ui/*Screen.kt`.
- `ui/JarvisViewModel.kt`: single shared AndroidViewModel. Holds settings, chat, task queue (demo),
  history (demo, in memory), and owns SpeechManager + TtsManager.
- `ui/components/Components.kt`: GlowCard, JarvisOrb (animated), StatusChip, ChoicePill, NavRow, etc.
- `ui/state/UiModels.kt`: VoiceLanguage, ChatMessage, HistoryEntry, AppSettings.
- `data/SettingsStore.kt`: non-secret settings in SharedPreferences.
- `voice/SpeechManager.kt` (SpeechRecognizer, bn-BD/en-US, partial results, offline preference),
  `voice/TtsManager.kt` (TextToSpeech).
- `core/model/Task.kt`: Task, TaskPlan, enums.
- Not yet: `ai/` (Phase 4), `offline/` (5), `automation/` (6), `engine/` (7), Room `data/db` (8).

## Wake word (checkpoint 3, unverified)
`voice/WakeWordService.kt` (mic foreground service, Vosk), `voice/WakeLogic.kt` (matcher, shared state,
`CommandBrain` placeholder), `ui/WakeWordSettings.kt`. vosk-android 0.3.75, jna 5.18.1, arm64 only;
model downloaded by CI. Details and tests: docs/WAKE_WORD.md.

## Technologies and versions
Gradle 8.9 (CI), AGP 8.7.3, Kotlin 1.9.24, Compose compiler 1.5.14, Compose BOM 2024.09.03,
Material3 + material-icons-core (BOM), activity-compose 1.9.2, lifecycle-runtime-ktx 2.8.6,
lifecycle-viewmodel-compose 2.8.6, coroutines 1.8.1, minSdk 26, target/compileSdk 35, JDK 17.

## Completed (code written, unverified)
Phase 1 skeleton; Phase 2 all 8 screens; Phase 3 speech recognition + TTS + mic permission flow.

## Currently working (verified): nothing yet — no build has been run.
## Incomplete: AI (4), offline engine (5), accessibility automation (6), task engine (7), Room DB (8), testing (9), packaging (10).
## Last completed task: Phase 3 code (voice) written.
## EXACT NEXT TASK
Run the GitHub Actions build. Fix any compile errors. Then run the docs/WAKE_WORD.md phone tests. Install the APK and run the Phase 2/3 tests in
REMAINING_TASKS.md section 0. Only then start Phase 4 (AI integration).


## Checkpoint 5 (0.4.2): NO_MATCH (code 7) fix — UNVERIFIED ON DEVICE
Reported: orb tap -> "I didn't catch that. (code 7 NO_MATCH)"; Gboard Bangla works; wake word works.
Root cause is NOT confirmed (no device log was available; no Android SDK in the authoring sandbox, so nothing was built or run).
Most probable causes found by code review, all addressed:
1. Mic hand-over race: SpeechManager waited a fixed 350 ms for Vosk (wake word) to release the mic. Now it waits for `WakeState.wakeMicHeld == false` (set by WakeWordService) + 250 ms.
2. Tapping the orb again before speaking called stopListening() -> NO_MATCH. Now a tap before speech = quiet cancel.
3. Offline preference / language pack missing can surface as NO_MATCH: policy retries online.
4. No audio reaching the service (muted mic, default vendor service): policy retries once with Google's service and then explains "no microphone audio reached the speech service".
5. Missing EXTRA_CALLING_PACKAGE, silence-length hints (1800/1500 ms), min length 1000 ms; MAX_RESULTS 3.
New diagnostics: device model, mic permission, isMicrophoneMute, audio mode, wakeMicHeld, per-attempt audio/spoke/peakRms, time-to-first-audio. "Try again" button on Voice screen.
NO_MATCH is never hidden: after retries the user sees a specific diagnosis + code.
Phase 4 (Online AI) is STILL NOT IMPLEMENTED (CommandBrain is a placeholder). Phases 5-10 also not started.
## EXACT NEXT TASK
Build via GitHub Actions (fix compile errors), install, test bn-BD and en-US with wake word OFF then ON, copy the Voice screen "Copy full log" and analyse it (see REMAINING_TASKS section 0c). Only then start Phase 4.


## Checkpoint 6 (0.5.0): Phase 4 Online AI code written - NOT BUILT, NOT TESTED
New: ai/AiClient.kt, ai/PlanParser.kt, ai/CommandBrain.kt (moved out of voice/WakeLogic.kt), data/SecureStore.kt, core/model/TaskIds.kt, docs/AI_PROXY.md, PlanParserTest.
Flow: JarvisViewModel.onUserInput and WakeWordService.wake -> CommandBrain.handle -> AiClient -> endpoint. Reply is spoken/shown; tasks are added to the Task Queue as PENDING/WAITING_CONFIRMATION but nothing executes until Phase 7. No endpoint configured or request fails -> clear error + "offline engine not built yet".
No offline fallback yet (Phase 5). No device log or CI error was supplied this session, so the NO_MATCH hypothesis (checkpoint 5) is still unverified.
## EXACT NEXT TASK
1) Build on GitHub Actions; fix compile errors (new risks: security-crypto alpha06, org.json test dep). 2) Run the NO_MATCH tests (REMAINING_TASKS 0c) and paste the Voice log. 3) Deploy docs/AI_PROXY.md worker, press Test connection, then try "Open Chrome then search weather" in Chat -> 2 tasks in Task Queue. 4) Then Phase 5 offline engine.
