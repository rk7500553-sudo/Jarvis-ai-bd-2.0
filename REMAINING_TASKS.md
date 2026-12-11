# REMAINING_TASKS (priority order)

## 0. Verify checkpoint 2 build and behaviour  ← DO THIS FIRST
- Files: whole project. Do: push to GitHub, run "Build Debug APK" workflow, fix errors.
- Expected: green build; APK installs.
- Test: (a) all 5 bottom tabs open; Home → History / AI Config / Permissions open, Back returns.
  (b) Voice tab → tap orb → allow mic → speak Bangla, then English → text appears and JARVIS speaks the reply.
  (c) Chat: type text → reply appears. (d) Tasks → Load demo plan → Review & confirm dialog works.
  (e) Settings switches survive closing and reopening the app.

## 0b. Verify wake word (right after 0)
- Run docs/WAKE_WORD.md tests. If "jarvis" is never detected, check logcat for a Vosk missing-word warning;
  if detection or battery is poor, try sherpa-onnx or openWakeWord.
- Phase 4 must replace the body of `CommandBrain.reply` (used by app AND service).

## 1. Phase 4 - AI integration
- Files: ai/AiClient.kt, ai/PlanParser.kt, data/SecureStore.kt; manifest INTERNET; gradle: security-crypto 1.1.0-alpha06 (or 1.0.0), and HttpURLConnection or OkHttp 4.12.0.
- Do: POST {command, language} to the user's https endpoint with optional token; expect JSON
  {"tasks":[{"type":"OPEN_APP","params":{"app":"Messenger"},"requiresConfirmation":false}, …], "reply":"…"}.
  Parse to TaskPlan; SEND_MESSAGE and CALL_CONTACT always requiresConfirmation = true regardless of AI output.
  Enable token field + "Test connection" in AiConfigScreen. In JarvisViewModel.onUserInput: if online & configured → AI; else → offline parser (Phase 5).
  Write a sample proxy (e.g. Cloudflare Worker) in docs/ that holds the real key.
- Depends: 0. Expected: command → task list in Task Queue (not executed yet). Test: unit test PlanParser with sample JSON; live test with endpoint.

## 2. Phase 5 - Offline engine
- Files: offline/OfflineParser.kt.
- Do: keyword/regex parser, Bangla + English: "open X"/"X খোলো", "search X"/"X সার্চ করো", "YouTube-এ X", split on "then/and then/তারপর/এবং". App name map (Messenger, WhatsApp, Chrome, YouTube…). Unknown → honest message.
- Depends: 0. Test: offline, say "Open Chrome then search weather" → 2 tasks.

## 3. Phase 6 - Accessibility/automation
- Files: automation/JarvisAccessibilityService.kt, res/xml/accessibility_config.xml, automation/AppLauncher.kt, strings (service description); manifest service with BIND_ACCESSIBILITY_SERVICE.
- Do: launch apps via package intents (needs <queries> for target packages); find nodes by text/viewId; set text; click. Permissions screen: real status + button to Accessibility settings.
- Depends: 0. Test: open Messenger, search contact, type text (do NOT send).

## 4. Phase 7 - Task engine
- Files: engine/TaskExecutor.kt, engine/Verifier.kt; replace demo queue in ViewModel.
- Do: sequential coroutine runner; pause at WAITING_CONFIRMATION until user approves (dialog already exists); cancel; verify each step (e.g. target app in foreground, text present); retry once; mark FAILED with reason. Foreground service + notification (POST_NOTIFICATIONS) for long runs.
- Depends: 1,2,3. Test: the Messenger + Chrome example end to end.

## 5. Phase 8 - Memory & history
- Files: data/db (Room entities, DAO, database), kapt/ksp setup (KSP 1.9.24-1.0.20, Room 2.6.1).
- Do: persist history + user memory facts; History screen reads DB. Test: history survives restart.

## 6. Phase 9 - Testing/bug fixing. 7. Phase 10 - Release packaging, final ZIP, docs.


## 0c. Verify NO_MATCH fix (checkpoint 5)  ← DO THIS FIRST
Test A: Wake Word OFF, language English, tap orb, say "what time is it". B: same in Bangla ("এখন কয়টা বাজে"). C and D: repeat with Wake Word ON. E: tap orb and stay silent -> should see a specific message + Try again. F: tap orb, tap again quickly -> quiet cancel, no error.
Copy the log (Voice screen > Copy full log) for any failure and paste it into the next chat.
Interpretation: `audio=false` -> mic not reaching service (muted, another app, vendor service); `audio=true spoke=false` -> speech not detected; `spoke=true` -> recognition/language problem (try bn-IN, check Google app voice language packs).


## Checkpoint 6 status
Phase 4 code written (unverified). Do section 0 and 0c first, then the proxy test above. Phase 5 is next: offline/OfflineParser.kt, plug into CommandBrain.handle as the fallback when AiResult.Failure is NOT_CONFIGURED / NO_INTERNET / TIMEOUT (and for simple commands first, to save cost/latency). Phase 1 item in section "1. Phase 4" is DONE (code only).
