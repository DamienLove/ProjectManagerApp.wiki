# IDE Plugin Guide

The Omni Remote Studio Plugin is a versatile component that can act as both a **Remote Client** and a **Host Server**.

## ?? NEW: Host Mode
You can now use your IDE as the primary gateway for your phone, eliminating the need to run the Standalone Python Agent.

### Setting up the Host
1. Open the **Omni Remote** tool window in Android Studio / IntelliJ.
2. Navigate to the **Host Mode** tab.
3. Set a **Host Port** (default `8766` to avoid conflict with the Standalone Agent).
4. Set a secure **Host Token**.
5. Click **Start Host**.
6. Your phone can now connect directly to your IDE's IP and Port using the token you just set.

## ?? Remote Settings (Client Mode)
Use this tab if you want your IDE to connect to a **Standalone Agent** running elsewhere on your workstation or network.
1. Enter the Host IP, Port, and Token of the agent.
2. Click **Test Connection**.

## Key Features
- **Project List**: Synchronized view of projects.
- **Remote Launch**: Open projects in a new IDE window from your phone.
- **Embedded Terminal**: Execute shell commands directly within the IDE's environment remotely.


