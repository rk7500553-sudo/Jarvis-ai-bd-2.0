# Wake word

## Engine choice (checked December 2026)
| Engine | Account/key | Licence | Verdict |
|---|---|---|---|
| Porcupine | AccessKey required | Commercial; free tier ended 30 June 2026 | Rejected |
| Vosk 0.3.75 + small en-us model | None | Apache 2.0 | **Used** |
| openWakeWord ("hey jarvis" model) | None | Pretrained models non-commercial; needs custom Android code | Later option |
| sherpa-onnx keyword spotting | None | Apache 2.0; manual library setup | Later option |

Vosk is a speech recogniser limited to a tiny word list, not a dedicated keyword spotter.
Expect more battery use and false triggers than a dedicated engine.

## Limitations
- Android only lets a microphone service start while the app is on screen. It cannot start at boot
  or restart itself. After a reboot, force stop or system kill, open JARVIS once.
- Closing the screen leaves the service running in principle; iQOO battery management may kill it.
  Allow background use / high background power consumption for JARVIS in phone settings.
- Android does not let this service open the app screen by itself: you get a notification instead (no overlay).
- Calls or other apps using the microphone can silence it. Locked-screen behaviour is untested.
- The command after the wake word uses Android SpeechRecognizer, which may send audio to Google
  unless offline recognition is available. Wake detection itself stays on the phone; nothing is saved.
- No AI Brain yet (Phase 4): commands get an honest "not connected" reply.

## Test on the phone (record pass/fail)
1. Turn Wake Word on: banner and notification show "Microphone ON", green dot visible.
2. Say "Jarvis", wait for the beep, speak a command: reply is shown and spoken.
3. Select "Hey Jarvis": "Jarvis" alone must NOT trigger.
4. Repeat from the home screen, screen off, after swiping the app away, and after 30 minutes.
5. Say nothing after the beep: stops at the timeout.
6. Turn off / Privacy mode (app and notification): green dot disappears.
7. Play TV or talk for 10 minutes: count false triggers.
8. Reboot: it must be off until JARVIS is opened.
