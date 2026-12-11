# FILE_MANIFEST
## Build config
- settings.gradle.kts / build.gradle.kts / gradle.properties: Gradle config.
- app/build.gradle.kts: module config, dependencies.
- app/proguard-rules.pro: (empty) shrinker rules.
- .github/workflows/build.yml: CI that builds the debug APK.
## Manifest and resources
- app/src/main/AndroidManifest.xml: RECORD_AUDIO, <queries> for speech/TTS, activity.
- res/values/{strings,colors,themes}.xml: app name, colors, window theme.
- res/drawable/ic_launcher_foreground.xml + mipmap-anydpi-v26/ic_launcher.xml: launcher icon.
- res/drawable/ic_mic.xml, ic_chat.xml: icons for orb and bottom bar.
## Kotlin (app/src/main/java/com/jarvis/ai/)
- JarvisApp.kt: Application class.
- MainActivity.kt: Compose host, edge-to-edge.
- core/model/Task.kt: Task, TaskType, TaskStatus, TaskPlan.
- data/SettingsStore.kt: saves non-secret settings.
- voice/SpeechManager.kt: speech recognition (bn-BD/en-US).
- voice/TtsManager.kt: text-to-speech.
- ui/Navigation.kt: Screen enum, JarvisRoot (scaffold, bottom bar, back stack).
- ui/JarvisViewModel.kt: shared state and actions.
- ui/TaskText.kt: task descriptions, status labels/colors.
- ui/PermissionUtils.kt: mic check, open app/TTS settings.
- ui/components/Components.kt: reusable UI (GlowCard, JarvisOrb, StatusChip, ChoicePill, NavRow, DemoBanner, EmptyState, field colors).
- ui/state/UiModels.kt: VoiceLanguage, ChatMessage, HistoryEntry, AppSettings.
- ui/theme/Theme.kt: dark futuristic colors/theme.
- ui/HomeScreen.kt, VoiceScreen.kt, ChatScreen.kt, TaskQueueScreen.kt, HistoryScreen.kt, SettingsScreen.kt, AiConfigScreen.kt, PermissionsScreen.kt: the 8 screens.
## Wake word
- voice/WakeWordService.kt: microphone foreground service.
- voice/WakeLogic.kt: phrases, matcher, shared state, CommandBrain.
- ui/WakeWordSettings.kt: settings section.
- app/src/test/java/com/jarvis/ai/WakeMatcherTest.kt: matcher tests.
- docs/WAKE_WORD.md: engine, licences, limitations, test plan.
## Docs
- README.md + 9 handover docs (PROJECT_STATE, COMPLETED_TASKS, REMAINING_TASKS, NEXT_PROMPT, TECHNICAL_NOTES, FILE_MANIFEST, KNOWN_ISSUES, CHANGELOG, HANDOVER_INSTRUCTIONS).


## Checkpoint 5 additions
- voice/SpeechLog.kt: in-app speech diagnostics (no transcripts).
- voice/SpeechPolicy.kt: pure retry/diagnosis rules after a speech error.
- app/src/test/.../SpeechPolicyTest.kt: unit tests for those rules.


## Checkpoint 6 additions (Phase 4)
- ai/AiClient.kt: HTTPS request, error classification and user messages.
- ai/PlanParser.kt: JSON -> Task list, safety rules.
- ai/CommandBrain.kt: entry point + conversation memory (replaces old object in voice/WakeLogic.kt).
- data/SecureStore.kt: encrypted access token.
- core/model/TaskIds.kt: shared task id counter.
- docs/AI_PROXY.md: endpoint contract + Cloudflare Worker sample.
- app/src/test/.../PlanParserTest.kt: parser unit tests.
