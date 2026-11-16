# Google Drive Integration Guide — Silent Dynamic Tracker (SDT)

This document provides a comprehensive, step-by-step guide for setting up, configuring, and verifying the Google Drive integration for **Silent Dynamic Tracker (SDT)**.

---

## 1. Architectural Overview & Privacy Model

Silent Dynamic Tracker operates on a **zero local database persistence** model. All persistent data is stored exclusively in the user's personal Google Drive using client-side REST API calls.

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant GIS as Google Identity Services (GIS)
    participant SDT as SDT React Client
    participant Drive as Google Drive REST API v3

    User->>SDT: Open http://localhost:5173
    SDT->>User: Render SignInPrompt (unauthenticated)
    User->>SDT: Click "Sign in with Google"
    SDT->>GIS: tokenClient.requestAccessToken()
    GIS->>User: Display Google Account Picker / Consent Dialog
    User->>GIS: Grant drive.file permission
    GIS-->>SDT: Return OAuth 2.0 Access Token (in-memory)
    SDT->>Drive: GET /files (Find or create "SilentDynamicTracker" folder)
    Drive-->>SDT: App folder ID
    SDT->>Drive: Fetch config.json & summary_index.json
    Drive-->>SDT: In-memory state hydrated
    SDT->>User: Render Dashboard
```

### 1.1 Key Principles

- **Minimal OAuth Scope (`drive.file`)**: The application requests only `https://www.googleapis.com/auth/drive.file`. This scope strictly restricts access to files and folders **created by this application**. The app cannot view, modify, or delete any other files in the user's Google Drive.
- **In-Memory Token Lifecycle**: OAuth access tokens are held exclusively in JavaScript memory (`GoogleAuthService`). Tokens are **never** written to `localStorage`, `sessionStorage`, cookies, or `IndexedDB`. Closing or refreshing the browser tab purges the session.
- **Direct Client-to-Drive Communication**: All CRUD operations against Google Drive are executed directly from the user's browser via HTTPS to `https://www.googleapis.com/drive/v3`. No journal entries or tokens ever pass through the backend proxy.

### 1.2 Google Drive Folder Structure

When authorized, SDT creates and manages the following hierarchy in the user's root Drive:

```
My Drive/
└── SilentDynamicTracker/          <-- Application root folder (drive.file scope)
    ├── config.json                <-- Questionnaire schema and user custom options
    ├── summary_index.json         <-- Lightweight index array for history and filters
    └── logs/                      <-- Daily logs subdirectory
        ├── 2026-11-15.json        <-- Full daily journal payload
        ├── 2026-11-16.json
        └── ...
```

---

## 2. Google Cloud Platform (GCP) Setup

To connect SDT with Google Drive, you must create an OAuth 2.0 Client ID in the Google Cloud Console.

### Step 2.1: Create or Select a Google Cloud Project

1. Navigate to the [Google Cloud Console](https://console.cloud.google.com/).
2. In the top navigation bar, click the project dropdown and select **New Project**.
3. Enter a project name (e.g., `Silent Dynamic Tracker`) and select your organization/billing account if applicable.
4. Click **Create** and wait for project provisioning to complete.
5. Ensure your new project is selected in the top bar.

### Step 2.2: Enable the Google Drive API

1. In the Google Cloud Console navigation menu, go to **APIs & Services** > **Library** (or visit the [API Library](https://console.cloud.google.com/apis/library)).
2. In the search box, search for **Google Drive API**.
3. Click on the **Google Drive API** result.
4. Click **Enable**.

> [!IMPORTANT]
> The Google Drive API must be enabled for your project, or authentication requests will fail with API disabled errors (`accessNotConfigured`).

### Step 2.3: Configure the OAuth Consent Screen

1. In the navigation menu, go to **APIs & Services** > **OAuth consent screen**.
2. Select **User Type**:
   - **External**: Recommended for personal accounts (`@gmail.com`).
   - **Internal**: Only available if you are using Google Workspace organization accounts.
3. Click **Create**.
4. Fill in the **App Information**:
   - **App name**: `Silent Dynamic Tracker`
   - **User support email**: Your email address.
   - **Developer contact information**: Your email address.
   - *(Optional)* Application logo and links may be left blank for development.
5. Click **Save and Continue**.
6. **Scopes**:
   - Click **Add or Remove Scopes**.
   - In the filter box, enter `drive.file` or search for `https://www.googleapis.com/auth/drive.file`.
   - Check the box next to `.../auth/drive.file` (*"See, edit, create, and delete only the specific Google Drive files you use with this app"*).
   - Click **Update**, then click **Save and Continue**.
7. **Test Users** (*Crucial for External apps in "Testing" mode*):
   - While the app publishing status is **Testing**, only registered test users can sign in.
   - Click **+ Add Users**.
   - Add your Google account email address (and any other accounts you plan to test with).
   - Click **Save and Continue**.
8. Review the summary and click **Back to Dashboard**.

### Step 2.4: Create OAuth 2.0 Credentials (Client ID)

1. In the navigation menu, go to **APIs & Services** > **Credentials**.
2. Click **+ Create Credentials** at the top, and select **OAuth client ID**.
3. Set **Application type** to **Web application**.
4. Set **Name** to `Silent Dynamic Tracker Web Client`.
5. Under **Authorized JavaScript origins**, click **+ Add URI** and add:
   - `http://localhost:5173` (Vite local development server)
   - `http://localhost:4173` (Vite preview server)
   - `http://127.0.0.1:5173` *(optional, for IP loopback)*
   - `https://your-production-domain.com` *(when deploying to production)*

> [!WARNING]
> Do NOT include a trailing slash in the origin URL (use `http://localhost:5173`, NOT `http://localhost:5173/`). Including a trailing slash will cause `origin_mismatch` errors.

6. Under **Authorized redirect URIs**:
   - With Google Identity Services (GIS) token model, authentication uses popup postMessage communication. However, you may leave this blank or add `http://localhost:5173` if required by your organizational policy.
7. Click **Create**.
8. A modal will appear displaying:
   - **Client ID** (formatted like `1234567890-abcdefg123456.apps.googleusercontent.com`)
   - **Client Secret** *(Note: client secret is NOT needed and MUST NOT be used in client-side applications).*
9. Copy your **Client ID**.

---

## 3. Application Configuration

### Step 3.1: Configure Frontend Environment Variables

1. In your terminal, navigate to the `frontend/` directory:
   ```bash
   cd frontend
   ```
2. Create or edit `.env`:
   ```bash
   touch .env
   ```
3. Set the `VITE_GOOGLE_CLIENT_ID` variable with the Client ID copied from Step 2.4:
   ```env
   VITE_GOOGLE_CLIENT_ID="YOUR_COPIED_CLIENT_ID.apps.googleusercontent.com"
   ```

> [!TIP]
> If `VITE_GOOGLE_CLIENT_ID` is not defined, the frontend falls back to `DEFAULT_CLIENT_ID` defined in `src/constants/authConstants.ts`. Setting it in `.env` overrides this default.

### Step 3.2: Verify HTML Script Inclusion

The Google Identity Services JavaScript library must be present in `frontend/index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Silent Dynamic Tracker</title>
    <!-- Google Identity Services client library -->
    <script src="https://accounts.google.com/gsi/client" async defer></script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## 4. Verification & Testing

### Step 4.1: Run Local Frontend Development Server

1. Start the Vite server:
   ```bash
   cd frontend
   npm run dev
   ```
2. Open your browser and navigate to `http://localhost:5173`.

### Step 4.2: Execute the Google Sign-In Flow

1. You should see the **Silent Dynamic Tracker** gateway card with the privacy badge:
   `Strict privacy: Scoped only to files created by this app (drive.file). Zero local storage.`
2. Click **Sign in with Google**.
3. A Google OAuth popup dialog will open:
   - Select your authorized Google account (must match one of the Test Users configured in Step 2.3).
   - Verify that the consent screen requests permission to:
     *"See, edit, create, and delete only the specific Google Drive files you use with this app"*.
   - Click **Continue** / **Allow**.
4. The popup closes, and SDT transitions into the **"Connecting to Google Drive..."** loading spinner.
5. The dashboard renders with the **Checklist** tab active.

### Step 4.3: Verify Google Drive Storage

1. Open [Google Drive](https://drive.google.com/) in a new tab using the same Google account.
2. Verify that a new folder named **`SilentDynamicTracker`** has been created.
3. Open the folder and confirm the presence of:
   - `config.json` (schema configuration)
   - `summary_index.json` (initialized index)
4. Submit a test journal log in SDT (tap a few options and click **Save Log**).
5. Back in Google Drive, verify that:
   - A `logs/` directory has been created.
   - A date file (e.g., `YYYY-MM-DD.json`) is present inside `logs/`.
   - `summary_index.json` has updated with the latest summary entry.

---

## 5. Troubleshooting & FAQ

### Issue: "Access blocked: Authorization Error (Error 400: origin_mismatch)"
- **Cause**: The current browser origin (e.g., `http://localhost:5173`) is not listed in the OAuth Client ID's **Authorized JavaScript origins**.
- **Fix**: Open Google Cloud Console > **APIs & Services** > **Credentials** > Click your OAuth Client ID > Under **Authorized JavaScript origins**, ensure `http://localhost:5173` is added exactly as shown without a trailing slash. Changes take 1–5 minutes to propagate.

### Issue: "Access blocked: App not verified (Error 403: access_denied)"
- **Cause**: The OAuth consent screen is in **Testing** mode and the account attempting to sign in is not added to the **Test Users** list.
- **Fix**: Open Google Cloud Console > **APIs & Services** > **OAuth consent screen** > Under **Test users**, click **Add Users** and add the specific `@gmail.com` address.

### Issue: Nothing happens when clicking "Sign in with Google"
- **Cause 1**: The GIS script `https://accounts.google.com/gsi/client` is blocked by an adblocker (e.g., uBlock Origin, Brave Shield, or Privacy Badger). Check DevTools Network tab.
- **Cause 2**: A popup blocker blocked the Google authentication popup. Allow popups for `localhost:5173`.
- **Cause 3**: Script tag missing from `index.html`. Ensure `<script src="https://accounts.google.com/gsi/client" async defer></script>` is present.

### Issue: "Sync Failed" / 401 Unauthorized Error on Boot
- **Cause**: Google OAuth 2.0 access tokens expire after 1 hour (3600 seconds).
- **Fix**: The application will automatically prompt you to re-authenticate when a session expires. Click **Retry Connection** or refresh the tab to obtain a fresh in-memory access token.

### Issue: Revoking App Access for Fresh Testing
- If you want to re-test the first-time consent screen:
  1. Go to [Google Account Third-Party Apps](https://myaccount.google.com/connections).
  2. Locate **Silent Dynamic Tracker**.
  3. Click **Delete all connections that you have with Silent Dynamic Tracker**.
  4. Return to SDT and click **Sign in with Google** to see the full consent dialog again.
