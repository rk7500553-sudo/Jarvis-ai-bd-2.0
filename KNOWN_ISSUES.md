# KNOWN_ISSUES
- **No build has ever been run.** Checkpoint 1 and 2 code is unverified. Possible failures: version mismatches,
  a wrong import, or icon vector errors. Fix workflow: copy the red error lines from the GitHub Actions log into Claude.
- Chat screen: with the keyboard open there may be an extra gap above the keyboard (bottom bar padding + IME padding). Cosmetic.
- Bangla recognition needs Google speech services; offline Bangla only works if the language pack is downloaded.
- Bangla TTS needs a Bangla voice installed (Settings › Text-to-speech output). App shows a message if missing.
- Task Queue and History show DEMO data only; nothing is executed yet.
- History is in memory only (lost when app closes) until Phase 8.
- `getPackageInfo(String, Int)` is deprecated on API 33+ (warning only).
- Future risk: Accessibility automation fragile across Messenger/WhatsApp updates; Android 16 background restrictions (mic and activity starts from background are blocked — keep listening foreground-only).
- Wake word is untested. vosk-android 0.3.75 may have 16 KB page-size problems on some devices. APK is much larger (model).


## Checkpoint 5 (0.4.2)
- NO_MATCH (code 7) fix is a code-review hypothesis; NOT verified on a device and NOT built. If it still happens, the new Voice-screen log shows which case applies (audio=false -> mic/service problem; audio=true spoke=false -> end-of-speech/language; spoke=true -> recognition).
- iQOO/Vivo ROMs may use a vendor default speech service; log line `default=` shows it. Retry switches to Google's service.
- Android 16: only one app captures mic at a time; the wake word is released before recognition (handshake), so wake word pauses during a command by design.


## Checkpoint 6 (0.5.0)
- Phase 4 never built or run. Unverified: EncryptedSharedPreferences on iQOO/Android 16 (if Keystore fails, token is not saved and an error shows), proxy sample never deployed.
- Request cannot be cancelled mid-flight (only the 15 s connect / 40 s read timeouts end it). If the app grabs the mic during a wake-word command, that command's AI answer is dropped.
- Conversation memory is in RAM only (lost when the app process dies). Tasks are queued, not executed.
- The "model" field is only a hint; the sample Worker ignores it.
- Command text goes to the user's endpoint and then to Anthropic. Typed text is sent even in Privacy mode (privacy mode only turns the microphone off).
