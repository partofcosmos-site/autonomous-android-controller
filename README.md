# Autonomous Android Controller

A rootless Python agent for controlling Android devices through Termux + Shizuku (`rish`, UID 2000) or from a PC over wireless ADB.

## Why Shizuku instead of AccessibilityService
Most Android automation scripts use `AccessibilityService`, which drops events during fast animations, struggles with Compose/Flutter/WebViews, triggers Android 13+ restricted-settings prompts, and drains battery. Running shell commands under UID 2000 via Shizuku gives direct access to `uiautomator`, `cmd`, `input`, `settings`, and `dumpsys` without rooting the phone or breaking Play Integrity.

## How it works
- **Capture & verify loop**: Reads the current UI tree and foreground activity, plans the next tap/type/swipe, waits ~1.2s for the screen to settle, and checks whether the UI actually changed. Dismisses stray keyboards or popups when they block an action.
- **Multi-provider key rotation**: Rotates across configured LLM API keys when a provider hits HTTP 429 or quota limits instead of crashing mid-task.
- **Tested on**: Samsung Galaxy M56 (SM-M566B) on Android 11+ / One UI.

## Requirements
- Python 3.10+
- Android 11+ with Shizuku running (for on-device Termux) or wireless ADB (for PC host)

## License
Apache-2.0 ([LICENSE](LICENSE))
