# Remote Agent Deep Dive

The agent manages the project lifecycle and provides the bridge to the Windows shell.

### Project Lifecycle
When you **Activate** a project:
1.  The agent copies the project from the "Cloud" path to the "Local" path.
2.  It scans for an `omni.json` manifest.
3.  **External Resources**: Restores any assets that were moved out of the project folder to save sync space.
4.  **Auto-Software**: Checks for required software IDs in the manifest and installs them via `winget` if missing.

When you **Deactivate** a project:
1.  It identifies external resources and moves them to a local `_omni_assets` folder.
2.  The project folder is copied to the "Cloud" path.
3.  The local copy is safely removed.

### 🛠️ Manifest File (`omni.json`)
Create an `omni.json` in your project root to enable advanced features:
`json
{
  "software": ["Git.Git", "NodeJS.LTS"],
  "external_paths": ["C:\\LargeAssets\\Project1"]
}
`
- `software`: List of WinGet IDs to ensure are installed.
- `external_paths`: Paths that should be "detached" during cloud sync.
