# JARVIS AI

Native Android personal voice assistant (Bengali + English). Kotlin, Jetpack Compose.

**Status:** Checkpoint 2 (Phases 1–3: screens + voice). NOT yet built or tested. See PROJECT_STATE.md.

## Build (phone only, via GitHub Actions)
1. Create a free GitHub account, make a new repository.
2. Upload all files of this project (keep folder structure; `.github/workflows/build.yml` must stay).
3. Open the **Actions** tab > **Build Debug APK** > **Run workflow**.
4. When it finishes (green tick), open the run and download the **jarvis-debug-apk** artifact (ZIP).
5. Unzip, tap the `.apk`, allow "install unknown apps" for your file manager/browser, install.

## Debugging
If the build is red, open the failed run, copy the red error lines, and send them to Claude.
Record them in KNOWN_ISSUES.md.

## Security principles
No API keys in the APK. Confirmation before sending messages or calls. Accessibility Service is
transparent and user-enabled only.
