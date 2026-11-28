# Auto-update channel

The desktop updater should:
1. Fetch `latest.json` over HTTPS.
2. Compare semantic versions with the installed version.
3. Download the release ZIP to a staging directory.
4. Verify SHA-256 against the manifest before extracting.
5. Reject absolute paths and path traversal in the ZIP.
6. Back up application binaries and configuration before swapping files.
7. Never overwrite the user's GTA SA folder, snapshots, workspaces, or .sampmod object store.
8. Restart the application and verify startup; roll back the application files if startup fails.

## Important
The manifest currently has an empty download URL and SHA-256 because no binary release has been published. The updater must show "No release published yet" rather than attempting an install.
