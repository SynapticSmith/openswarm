# Open Swarm: Complete Setup and User Guide

Welcome to **Open Swarm**! This guide is written specifically for users who have no prior experience setting up software environments, running local servers, or connecting APIs.

By the end of this guide, you will have Open Swarm running on your machine, connected to the services you need, and you will even know how to package it into a desktop app.

---

## 1. System Requirements & Prerequisites

Open Swarm requires three primary tools to function properly. You must install these before doing anything else.

### Step 1: Install Git
Git allows you to download (or "clone") the code from the internet.
*   **Windows**: Download and install from [gitforwindows.org](https://gitforwindows.org/). Accept all default settings during installation.
*   **macOS**: Open your "Terminal" app (search for it in Spotlight). Type `git --version` and hit Enter. If it prompts you to install command line developer tools, click Install.
*   **Linux (Ubuntu/Debian)**: Open terminal and run `sudo apt update && sudo apt install git`

### Step 2: Install Python (Version 3.11 or newer)
Python is the engine that runs the Open Swarm backend.
*   **Windows**: Download the latest Python installer from [python.org/downloads](https://www.python.org/downloads/windows/). **CRITICAL**: When you open the installer, check the box that says **"Add python.exe to PATH"** at the very bottom before clicking Install.
*   **macOS**: Download the macOS installer from [python.org/downloads](https://www.python.org/downloads/macos/) and run it.
*   **Linux (Ubuntu/Debian)**: Run `sudo apt install python3 python3-venv python3-pip`

### Step 3: Install Node.js (Version 18 or newer)
Node.js runs the user interface (the frontend) and the desktop shell.
*   **Windows / macOS**: Go to [nodejs.org](https://nodejs.org/) and download the "LTS" (Long Term Support) version. Run the installer and accept defaults.
*   **Linux (Ubuntu/Debian)**: We recommend using NVM (Node Version Manager):
    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
    # Close and reopen your terminal, then run:
    nvm install 22
    nvm use 22
    ```

### Step 4: Verify Installation
Open a fresh Terminal (macOS/Linux) or Command Prompt (Windows) and type the following commands one by one to ensure everything installed correctly:
```bash
git --version
python --version    # (On macOS/Linux, you might need to use `python3 --version`)
node --version
```
If each command prints a version number, you are ready to proceed!

---

## 2. Download (Clone) Open Swarm

Now you need to download the code to your computer.

1. Open your Terminal or Command Prompt.
2. Navigate to the folder where you want to store the project (e.g., your Desktop or Documents).
    ```bash
    cd Desktop
    ```
3. Run the clone command:
    ```bash
    git clone https://github.com/openswarm-ai/openswarm.git
    ```
4. Enter the newly created folder:
    ```bash
    cd openswarm
    ```

From now on, **all commands must be run from inside this `openswarm` folder**.

---

## 3. Connecting to External Services (API Keys & OAuth)

To make Open Swarm smart, it needs to connect to the "brains" (Anthropic's Claude) and your tools (like Google Workspace).

### A. The Anthropic API Key (Required for AI features)
Open Swarm relies on Anthropic's Claude API to process prompts.

1. Go to [console.anthropic.com](https://console.anthropic.com/) and create an account.
2. Add a payment method to fund your account (API usage costs money).
3. Navigate to **API Keys** and click **Create Key**.
4. Copy the long string of text (your API key).
5. **Where to put it:** You don't need a config file for this! Simply run Open Swarm (instructions below), open the app, go to the **Settings page in the User Interface**, and paste your key there.

### B. Google Workspace Integration (Optional, for Gmail/Calendar/Drive tools)
If you want your AI agents to read your emails or check your calendar, you need to set up Google OAuth.

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (name it "Open Swarm Local" or similar).
3. In the left sidebar, click **APIs & Services** -> **Library**.
4. Search for and **Enable** the following APIs:
    *   Gmail API
    *   Google Calendar API
    *   Google Drive API
    *   People API (for contacts)
5. Go to **APIs & Services** -> **Credentials**.
6. Click **Create Credentials** -> **OAuth client ID**.
7. If asked to configure the "Consent Screen":
    *   Choose **External**.
    *   Fill in required fields (app name, your email).
    *   Add your own email address as a **Test User** (Very important!).
8. Back on the Credentials page, choose **Web application** as the application type.
9. Under **Authorized redirect URIs**, add exactly this link:
    *   `http://localhost:8324/api/tools/oauth/callback`
10. Click Create. You will be given a **Client ID** and a **Client Secret**.

**Applying the Google Credentials to Open Swarm:**
1. In your `openswarm` folder, navigate into the `backend` folder.
2. You will see a file named `.env.example`. Duplicate this file and rename the copy to exactly `.env` (with the dot at the start).
3. Open the `.env` file in any text editor (Notepad, TextEdit, VS Code).
4. Paste your credentials into the corresponding lines:
    ```env
    BACKEND_PORT=8324
    GOOGLE_OAUTH_CLIENT_ID=paste-your-client-id-here
    GOOGLE_OAUTH_CLIENT_SECRET=paste-your-client-secret-here
    ```
5. Save the file.
6. Once you launch the app, go to the **Tools** page in the UI, select a Google tool, and click **Connect**. It will open a Google sign-in window to authenticate.

---

## 4. Running Open Swarm Locally (Development Mode)

If you just want to run the app on your computer, the repository includes handy run scripts that start the Backend, Frontend, and Desktop shell all at once.

Ensure your terminal is in the root `openswarm` directory.

### On macOS / Linux:
Run the start script by typing:
```bash
bash run.sh
```
*Note: The first time you run this, it will take several minutes to download dependencies (like python packages, uv/uvx for MCP tools, and node modules). Let it run until it says "All services are running".*

### On Windows:
Run the PowerShell start script:
```powershell
.\run.ps1
```
*(If Windows gives you an error about execution policies, open PowerShell as Administrator and run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, then try again).*

### How to Access the App:
Once the script successfully boots up:
*   The **Desktop App** (Electron shell) will pop open automatically.
*   You can also view it in your web browser at: **[http://localhost:3000](http://localhost:3000)**
*   The API backend runs at **[http://localhost:8324](http://localhost:8324)**

To stop the app, simply go back to the terminal where you ran the script and press **Ctrl + C**.

---

## 5. Building the Desktop App (Packaging for Production)

If you want to package Open Swarm into a standalone executable (like a `.dmg` for Mac or an `.exe` for Windows) so you can share it or run it without using the terminal, follow these steps.

Make sure all instances of the development server are stopped (Ctrl + C) before building.

### Building on macOS:
1. Open your terminal in the `openswarm` folder.
2. Run the build script:
    ```bash
    bash scripts/build-app.sh
    ```
3. The script will bundle Python, compile the React frontend, and package it using Electron. This takes time.
4. When finished, your `.dmg` installer will be located in the `electron/dist/` folder.

*(Note for Mac Developers: If you wish to code-sign and notarize your app for public distribution, you must populate `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, and `APPLE_TEAM_ID` in `backend/.env` and run `bash scripts/build-app.sh --publish`).*

### Building on Windows:
1. Open PowerShell in the `openswarm` folder.
2. Run the Windows build script:
    ```powershell
    .\scripts\build-app-win.ps1
    ```
3. Once completed, your Windows Setup executable will be located in the `electron\dist\` folder.

---

## 6. Common Troubleshooting

*   **"Address already in use" (Errno 48 / Port 8324 or 3000 is blocked)**
    This means an old instance of Open Swarm didn't shut down properly.
    *   *Mac/Linux:* Open terminal and run `kill -9 $(lsof -ti :8324)` and `kill -9 $(lsof -ti :3000)`.
    *   *Windows:* Restart your computer, or find Node.js/Python in the Task Manager and force close them.
*   **"Python/Node command not found"**
    You skipped the installation steps, or you didn't add Python/Node to your system PATH. Re-run their installers and look for the "Add to PATH" checkbox.
*   **Tools or agents aren't working but the UI loads**
    Make sure you have inserted a valid Anthropic API key in the app Settings. Without a valid key (and funded account), the agents cannot think.
*   **`playwright install` errors**
    Some background features may require browser binaries. Open a terminal in the `backend` folder and manually run `pip install playwright` followed by `playwright install`.
