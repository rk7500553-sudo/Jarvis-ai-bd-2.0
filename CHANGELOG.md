# CHANGELOG
## 0.3.0 (Checkpoint 2: Phases 2–3)
- Added 8 screens: Home, Voice, Chat, Task Queue, Task History, Settings, AI Configuration, Permissions.
- Added simple navigation with bottom bar and Back button support (Navigation.kt).
- Replaced Phase 1 placeholder HomeScreen with real Home screen.
- Added JarvisViewModel, SettingsStore, UI models, shared components (animated orb).
- Added SpeechManager (Bangla/English) and TtsManager; RECORD_AUDIO permission; <queries> for speech/TTS services.
- MainActivity now uses enableEdgeToEdge() and JarvisRoot.
- Dependencies: + material-icons-core, + lifecycle-viewmodel-compose 2.8.6. versionCode 3 / 0.3.0.
## 0.1.0 (Phase 1)
- Initial project skeleton, theme, Task model, CI workflow, handover system.

## 0.4.0 - 2026-12-11
- Offline wake word, wake settings, privacy mode, matcher tests (unverified).


## 0.4.2 - 2026-12-11 (checkpoint 5)
- Speech: mic hand-over handshake (WakeState.wakeMicHeld), SpeechPolicy (retry rules for NO_MATCH/CLIENT/BUSY/language), quiet cancel on early tap, new intent extras, detailed logging, Try again button, SpeechPolicyTest. Unverified (no build run).

## 0.5.0 - 2026-12-11 (checkpoint 6: Phase 4 Online AI) - UNBUILT, UNTESTED
- Added ai/AiClient.kt (HTTPS POST to user endpoint, bearer token, timeouts, classified errors in Bangla/English), ai/PlanParser.kt (JSON -> tasks; SEND_MESSAGE/CALL_CONTACT forced to confirmation; max 10 tasks), ai/CommandBrain.kt (replaces the placeholder; shared conversation memory, last 6 exchanges, in memory only), data/SecureStore.kt (EncryptedSharedPreferences token), core/model/TaskIds.kt.
- AI Configuration screen: working token field, remove token, Test connection. Chat shows "thinking". AI tasks go to the Task Queue (queued, NOT executed).
- WakeState.commands is now WakeCommand(said, reply, tasks). INTERNET permission. security-crypto 1.1.0-alpha06, test dep org.json. PlanParserTest. docs/AI_PROXY.md (Cloudflare Worker sample). versionCode 7.
