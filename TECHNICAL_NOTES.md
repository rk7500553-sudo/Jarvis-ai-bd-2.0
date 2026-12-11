# TECHNICAL_NOTES
- No Gradle wrapper jar (cannot be generated offline); CI uses gradle/actions/setup-gradle with Gradle 8.9. Add wrapper later if wanted.
- Theme uses framework `android:Theme.Material.NoActionBar` to avoid the Material Components dependency.
- minSdk 26 so only `mipmap-anydpi-v26` launcher icon exists.
- API key policy: the app calls a user-configured endpoint; recommended to put the real AI key on a small server/proxy. User-entered keys, if any, go in EncryptedSharedPreferences.
- Android 16 limits: background mic/app starts are restricted; keep assistant foreground-service based (Phase 3/7).
- Messenger/WhatsApp automation via Accessibility depends on those apps' UI and can break with updates.
- (Checkpoint 2) Navigation is a hand-made back stack (enum Screen + rememberSaveable list) to avoid adding navigation-compose and its version risks. Bottom-tab taps reset the stack to Home → tab.
- (Checkpoint 2) One AndroidViewModel shared by all screens; SpeechManager/TtsManager use applicationContext and are released in onCleared().
- (Checkpoint 2) Speech: SpeechRecognizer must be used on the main thread. EXTRA_PREFER_OFFLINE only when the user enables it. Error codes 12/13 = language not supported/unavailable (API 31+).
- (Checkpoint 2) Icons: material-icons-core only (no "extended" to keep APK small); mic/chat icons are vector drawables.
- (Checkpoint 2) Reply text is honest: until Phase 4/5 JARVIS says it heard the command and that no action was taken.
- (Checkpoint 5) SpeechManager creates a new SpeechRecognizer per attempt, waits for WakeState.wakeMicHeld=false, retries per SpeechPolicy (max 3 attempts), and never swallows NO_MATCH: final failure shows a diagnosis plus the raw code.

- (Checkpoint 6) Network uses HttpURLConnection on Dispatchers.IO (no OkHttp dependency). https:// enforced in app (target SDK 35 also blocks cleartext). A Mutex in CommandBrain keeps conversation order. Task ids come from TaskIds (service and app share one process). Unit tests need real org.json (testImplementation org.json:json) because Android's is stubbed on the JVM.
