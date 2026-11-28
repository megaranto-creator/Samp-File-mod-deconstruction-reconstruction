# SAMP Modpack Deconstructor & Reconstructor

**An open-source Windows desktop toolkit for GTA San Andreas modpack maintenance.**

SAMP MODLAB is being developed to help players inspect, organize, deconstruct, modify, validate, and reconstruct GTA San Andreas modpacks with recoverable file operations.

## Planned and implemented project areas

- Folder and archive inventory for GTA SA modpacks.
- Asset grouping and metadata inspection.
- Workspace-based editing, with optional direct-folder operations.
- File replacement and removal with snapshots, backup, and rollback.
- Transaction journal and recovery after an interrupted operation.
- Duplicate and selected configuration-conflict checks.
- Crash-log triage with optional AI-assisted diagnosis.
- Reversible repair proposals, such as quarantining a suspected mod or restoring a saved version.
- Windows desktop packaging and an integrity-checked update channel.

## Repository status

The repository currently contains the public project description, update manifest scaffold, and a Windows GitHub Actions workflow. **The complete desktop application source and a signed/published Windows release have not yet been added here.** Until those are published, this repository is not a download page for a ready-to-run EXE.

## Auto-update design

The desktop application will read `latest.json`, compare versions, download a ZIP release over HTTPS, verify its SHA-256 digest, stage the update, preserve user data, and roll back program files if installation or startup verification fails.

The current manifest intentionally has an empty download URL and checksum. The application must report that no release is available instead of attempting an update.

## Safety and privacy

- Back up the GTA SA folder before editing it.
- Prefer a workspace copy over direct editing of the game installation.
- AI diagnosis is advisory; repairs must be reversible and verified.
- The app should never overwrite GTA SA files while performing an application update.
- Never commit API keys, access tokens, personal crash logs, game executables, copyrighted game assets, or private mod files.

## Contributing

Issues and pull requests are welcome. Please include reproducible steps, relevant sanitized logs, and the exact app version. Do not upload copyrighted game files or secrets.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or sponsored by Rockstar Games or the SA-MP team.
