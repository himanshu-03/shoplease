# ShopLease: Branch-Based Android CI/CD Requirements

Repo: `himanshu-03/shoplease`
Stack: Vite + React web app, wrapped with Capacitor (Android), Firebase (Auth/Firestore), GitHub Actions.

---

## 1. Pipeline Overview & Branch Strategy

Pushing to a branch automatically triggers GitHub Actions to produce the appropriate Android build output.

| Branch | Build Produced | Audience | Target Output |
|---|---|---|---|
| `develop` | Debug **APK** | Developers & Internal Testers | GitHub Pre-release (`dev-*`, keeps latest 10) & Artifact (`shoplease-debug-apk`) |
| `release` | Signed **APK & AAB** | Invited Testers / Staging | GitHub Pre-release (`rc-*`), Artifacts (`shoplease-release-apk`, `shoplease-release-aab`) & Play Internal track |
| `main` | Signed **APK & AAB** | Production Users | GitHub Release (`v*`), Artifacts (`shoplease-production-apk`, `shoplease-production-aab`) & Play Production Draft |

**Git Flow:** `feature/*` → PR → `develop` → PR → `release` → PR → `main`.

---

## 2. GitHub Repository Secrets & Variables Reference

Navigate to **GitHub Repository → Settings → Secrets and variables → Actions**.

### A. Web Build Secrets (Optional overrides for `npm run build`)

If omitted, builds default to `firebase-applet-config.json`. Set these secrets to override Firebase or OAuth client configuration per environment:

- `VITE_FIREBASE_API_KEY`: Firebase web API key
- `VITE_FIREBASE_AUTH_DOMAIN`: Firebase auth domain (`rich-brace-cf6vf.firebaseapp.com`)
- `VITE_FIREBASE_PROJECT_ID`: Firebase project ID (`rich-brace-cf6vf`)
- `VITE_FIREBASE_STORAGE_BUCKET`: Firebase storage bucket
- `VITE_FIREBASE_MESSAGING_SENDER_ID`: Firebase messaging sender ID
- `VITE_FIREBASE_APP_ID`: Firebase web app ID
- `VITE_GOOGLE_WEB_CLIENT_ID`: Web OAuth 2.0 Client ID for Credential Manager Google Sign-In

### B. Release Signing Secrets (Required for Signed Release APKs & Play Store AABs)

These secrets enable Gradle to cryptographically sign release builds automatically:

1. **Generate Keystore locally:**
   ```bash
   keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias shoplease
   ```
2. **Encode Keystore to Base64:**
   ```bash
   base64 -w 0 release.jks        # Linux
   base64 -i release.jks | pbcopy # macOS
   ```
3. **Add Secrets in GitHub:**
   - `KEYSTORE_BASE64`: The full base64-encoded string of `release.jks`
   - `KEYSTORE_PASSWORD`: The password set for the keystore
   - `KEY_ALIAS`: `shoplease`
   - `KEY_PASSWORD`: The password set for the key alias

*(Note: If `KEYSTORE_BASE64` is not set yet, the pipeline automatically falls back to building a debug APK.)*

### C. Google Sign-In Keystore & SHA-1 Setup (Required for Google Sign-In in APKs & Play Store)

Google Sign-In on Android validates both the APK **package name** (`com.himanshu.shoplease`) and **signing certificate SHA-1** against Firebase:

1. **For Debug APKs (`develop` or fallback builds):**
   - GitHub Actions generates an ephemeral `~/.android/debug.keystore` unless `DEBUG_KEYSTORE_BASE64` is provided:
     ```bash
     base64 -w 0 ~/.android/debug.keystore   # Linux
     base64 -i ~/.android/debug.keystore     # macOS
     ```
   - Add `DEBUG_KEYSTORE_BASE64` to GitHub Secrets so every CI debug APK uses your consistent debug SHA-1, OR copy the SHA-1 printed in the GitHub Actions **"Print Built APK Signing SHA-1"** log step into Firebase Console.
2. **For Release APKs & Play Store AABs (`release` / `main` with `KEYSTORE_BASE64`):**
   - Get the release upload keystore SHA-1:
     ```bash
     keytool -list -v -keystore release.jks -alias shoplease
     ```
   - Add **both** your **Upload Key SHA-1** and **Google Play App Signing SHA-1** (from Play Console → *Setup → App integrity*) in **Firebase Console → Project Settings → Your apps → Android (`com.himanshu.shoplease`) → Add fingerprint**, then download the updated `google-services.json` into `android/app/google-services.json`.

### D. Repository Variables (Under the "Variables" Tab)

- `VERSION_CODE_OFFSET`: Set value to `0` (or higher if manual builds were previously uploaded). Used to ensure `versionCode` continuously auto-increments.

---

## 3. Play Store Activation Guide

1. **Play Console App Creation**:
   - Create an app on Google Play Console under package name `com.himanshu.shoplease`.
   - Upload the first signed `.aab` (`shoplease-release-aab`) manually to **Internal Testing** so Google Play initializes the package record.
2. **Google Cloud Service Account (for automated CI uploads)**:
   - Create a Service Account in Google Cloud with **Google Play Android Developer API** enabled and download its JSON key.
   - Invite the service account email in Play Console (**Users & Permissions**) with release permissions for ShopLease.
   - Add `PLAY_SERVICE_ACCOUNT_JSON` to GitHub Secrets; the workflow automatically uploads `.aab` builds on `release` (`internal`) and `main` (`production` draft).
