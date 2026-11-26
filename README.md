# JARVIS Android starter

A beginner-friendly Android voice-assistant starter project.

## Included features
- Tap-to-speak speech recognition (requires a speech recognition service; offline availability depends on the phone and installed language packs).
- Spoken replies using Android Text-to-Speech.
- Basic commands: greeting, current time, open YouTube, open Google, and web search.
- GitHub Actions workflow to build a debug APK.

## Build
The GitHub Actions workflow installs Gradle 8.9 and runs `gradle :app:assembleDebug`.
Open the repository's **Actions** tab and run **Build JARVIS APK**. Download the `JARVIS-debug-APK` artifact from a successful run.

This is a starter version, not a full always-listening AI assistant. Microphone access is requested when you tap the listen button.
