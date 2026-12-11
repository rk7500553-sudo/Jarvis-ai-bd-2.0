# NEXT_PROMPT (copy everything below into a new Claude chat, with JarvisAI_checkpoint6.zip attached)

You are continuing the Android project JARVIS AI (Kotlin + Jetpack Compose, package com.jarvis.ai). The user is a beginner using only an Android phone (iQOO, Android 16), builds via GitHub Actions; explain every step simply and reply in Bangla when the user writes Bangla.

State: checkpoint 6 (0.5.0). Phase 4 Online AI code is written (ai/AiClient, PlanParser, CommandBrain, data/SecureStore, docs/AI_PROXY.md) but NOT built or tested. Before that: checkpoint 5 (0.4.2). Screens, voice, Vosk wake word exist. NO BUILD HAS EVER BEEN RUN, so never claim anything works. Checkpoint 5 changed speech recognition to fix NO_MATCH (code 7): mic handshake with the wake word, retry policy (voice/SpeechPolicy.kt), quiet cancel, diagnostics. This is a hypothesis, not confirmed.

Do in order:
1. Read PROJECT_STATE.md, REMAINING_TASKS.md, KNOWN_ISSUES.md, CHANGELOG.md, TECHNICAL_NOTES.md, FILE_MANIFEST.md, docs/WAKE_WORD.md and the source. Do not rebuild completed features or overwrite files unread.
2. If the user pastes GitHub Actions errors, fix them first. If they paste the Voice-screen log, analyse it using REMAINING_TASKS section 0c and fix the real cause (do not just hide NO_MATCH).
3. (Phase 4 Online AI: code written in checkpoint 6, verify only; original spec follows): ai/AiClient.kt, ai/PlanParser.kt, data/SecureStore.kt (EncryptedSharedPreferences), INTERNET permission, replace CommandBrain.reply (used by app and wake service), Claude API via user proxy/endpoint, no hardcoded API key, clear errors, conversation context, Bangla+English.
4. Next is Phase 5 offline (plug into CommandBrain.handle as fallback) engine (time/date, calculator, open app/settings, flashlight), Phase 6 app launcher + Accessibility service, Phase 7 task queue/executor with confirmation, retry, cancel, Phase 8 Room history, settings completion (speech speed/volume, privacy, permission status), Phase 9 testing, Phase 10 packaging.
5. Rules: confirm before sending messages/calls; no secret recording; mic indicator always visible; no placeholders presented as working; each phase small, keep GitHub Actions build working; update ALL handover docs and give a new checkpoint ZIP (name JarvisAI_checkpointN.zip, higher N than before) after each phase.
