# Setup Guide: Firebase (Google Sign-In) + Google Apps Script Backend

Follow these steps to connect **3D Model Vault** to your own personal **Google Drive** and secured free-tier **Firebase Realtime Database**.

---

## Step 1: Create & Secure Your Free Firebase Realtime Database

1. Go to the [Firebase Console](https://console.firebase.google.com/) and open (or create) your project (e.g. `3d-model-vault`).
2. In the left sidebar, go to **Build → Realtime Database** and click **Create Database** (start in **Locked Mode**).
3. Copy your database URL — it looks like:
   ```text
   https://your-project-id-default-rtdb.firebaseio.com
   ```
4. Enable **Google Sign-In**:
   - In the left sidebar, go to **Build → Authentication** *(if not listed under Build, click **All products** and select **Authentication**)* → click **Get started**.
   - Under **Sign-in method**, click **Google**, toggle **Enable**, pick your support email, and click **Save**.
   - Click the **Settings** tab (top of the Authentication page) → **Authorized domains** → **Add domain** → add `keithhurley.github.io` (or your custom hosting domain).
5. Copy your **Web API Key**:
   - Click the gear icon (**⚙️ Project Settings**) → **General** tab.
   - If **Web API Key** is blank, scroll to **Your apps**, click **`</>`** (Web), register a web app, and then return to **Project Settings → General**.
   - Copy the **Web API Key** (`AIzaSy...`).
6. Lock down **Realtime Database Rules**:
   - Go to **Build → Realtime Database → Rules**.
   - Replace the rules with the template from [`database.rules.json`](../database.rules.json), substituting your Google email address:
     ```json
     {
       "rules": {
         ".read": "auth != null && auth.token.email === 'you@gmail.com' && auth.token.email_verified === true",
         ".write": "auth != null && auth.token.email === 'you@gmail.com' && auth.token.email_verified === true"
       }
     }
     ```
   - Click **Publish**.

---

## Step 2: Deploy the Google Apps Script Backend (`backend/Code.gs`)

1. Open [script.google.com](https://script.google.com/) (signed into the **same Google account** that owns your Firebase project) and open your **3D Model Vault Backend** project.
2. Paste the entire contents of [`backend/Code.gs`](../backend/Code.gs) into `Code.gs`.
3. Add the Firebase OAuth scopes to `appsscript.json`:
   - Click **Project Settings** (gear icon on the left) and check **Show "appsscript.json" manifest file in editor**.
   - Return to the **Editor (`<>`)**, click **`appsscript.json`** in the left file list, and replace its contents with [`backend/appsscript.json`](../backend/appsscript.json).
4. Under **Project Settings → Script Properties**, confirm:
   - **`FIREBASE_DB_URL`**: Your Firebase Realtime Database URL from Step 1.
   - **`VAULT_ROOT_FOLDER`** *(optional)*: `3D Model Vault`
   - **`API_SECRET`** *(optional)*: Shared secret token for webhook calls.
   - **`TELEGRAM_BOT_TOKEN`** *(optional)*: Your Telegram bot token from `@BotFather`.
5. Click **Deploy → Manage deployments → Edit (pencil icon) → Version: New version → Deploy** (or **New deployment** for a first-time setup):
   - Type: **Web app**
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
   - Authorize the updated Drive + Firebase permissions when prompted.

---

## Step 3: Verify & Connect to the Web App

1. Test your Apps Script URL by opening it in a browser with `?action=ping`:
   ```text
   https://script.google.com/macros/s/AKfycb.../exec?action=ping
   ```
   You should see `"ok": true`, `"firebaseConfigured": true`, and `"firebaseAuthMode": "google_oauth"`.
2. Open your **3D Model Vault** web app ([GitHub Pages](https://keithhurley.github.io/3d-model-vault/)), go to the **⚙️ Setup** tab:
   - Paste your **Firebase Realtime Database URL**, **Firebase Web API Key**, and **Google Apps Script Web App URL**.
   - Click **Sign in with Google** and pick your Google account.
   - Click **Test & Save** and confirm `Firebase: OK (Authenticated)`.
