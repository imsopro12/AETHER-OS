# AETHER Android APK project

This is an Android-buildable Capacitor wrapper for the AETHER web interface. It is a starting APK project, not a finished native assistant.

## Build an APK using GitHub Actions (phone-friendly)

1. Create/open your GitHub repository.
2. Upload **all files and folders inside this ZIP** to the repository root (not just this ZIP).
3. Commit the files to `main` (or `master`).
4. Open the repository's **Actions** tab.
5. Select **Build AETHER Android APK** and tap **Run workflow** if it has not started automatically.
6. Wait for the workflow to finish with a green check.
7. Open that workflow run, scroll to **Artifacts**, and download `AETHER-debug-APK`.
8. Extract the artifact ZIP. It contains `app-debug.apk`.

## Important

- This creates a debug APK for testing. It is not a Play Store release or signed production build.
- The current app is a WebView wrapper around `www/index.html`.
- A Gemini API key is not included. Never put API keys in frontend files or commit them to GitHub.
- This wrapper does not yet provide a reliable always-on wake word, background microphone service, full cross-app control, or native screen understanding. Those require separate Android-native implementation and user-granted permissions.
- If GitHub Actions fails, open the failed step and share its error screenshot.
