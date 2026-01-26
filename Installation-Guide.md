# Installation Guide

## 📦 Direct Downloads (v4.7.1)

- **Sync UI (Desktop)**: [OmniProjectSync.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniProjectSync.exe)
- **Android App**: [OmniProjectRemote.apk](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniProjectRemote.apk)
- **Remote Agent Installer**: [OmniRemoteAgentSetup.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniRemoteAgentSetup.exe)
- **Remote Agent Portable**: [OmniRemoteAgentPortable.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniRemoteAgentPortable.exe)
- **Remote Agent Standalone**: [OmniRemoteAgent.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniRemoteAgent.exe)
- **IDE Plugin**: [AndroidStudioPlugin.zip](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/AndroidStudioPlugin.zip)
- **Config Template**: [secrets.env.template](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/secrets.env.template)

---

## 1. Sync UI (Desktop)
The Sync UI manages local/cloud project activation and per-project software.

1. Download [OmniProjectSync.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniProjectSync.exe).
2. Place it anywhere on your workstation.
3. Ensure your `secrets.env` is alongside the EXE if you want Firebase sync.
4. Use **Menu → Installed Apps** to map installed programs to projects.

---

## 2. Remote Agent (Windows)
The Remote Agent is the core of the system and should run on the computer where your projects live.

### Option A: Windows Installer (Recommended)
1. Download [OmniRemoteAgentSetup.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniRemoteAgentSetup.exe).
2. Run the installer and follow the instructions.
3. Once installed, navigate to the installation directory (usually `C:\Program Files (x86)\OmniRemoteAgent`).
4. Copy `secrets.env.template` to `secrets.env` and fill in your Firebase credentials and project settings.

### Option B: Portable Executable
1. Download [OmniRemoteAgentPortable.exe](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniRemoteAgentPortable.exe).
2. Place it in a folder of your choice.
3. Place a `secrets.env` file in the same folder.
4. Run the executable.

### Cloudflare Tunnel (Optional)
- If `cloudflared` is installed, the agent will open a tunnel automatically.
- The public host is saved to `secrets.env` as `REMOTE_PUBLIC_HOST` and `REMOTE_TUNNEL_URL`.
- Firebase connection info is updated automatically.

---

## 3. Android App
1. Download [OmniProjectRemote.apk](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/OmniProjectRemote.apk).
2. Enable "Install from Unknown Sources" on your device if necessary.
3. Open the APK to install.
4. Sign in and allow it to auto-pull host info from Firebase (preferred).
5. Manual host/IP setup is still supported if needed.

---

## 4. IDE Plugin (Android Studio / IntelliJ)
1. Download [AndroidStudioPlugin.zip](https://github.com/DamienLove/ProjectManagerApp/releases/download/v4.7.1/AndroidStudioPlugin.zip).
2. In Android Studio, go to `Settings` → `Plugins`.
3. Click the gear icon and select `Install Plugin from Disk...`.
4. Select the downloaded ZIP file and restart the IDE.
