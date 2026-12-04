# Diab's System — desktop app releases

Downloads for the Diab's System desktop app, the office management panel.
This repository holds releases only. It contains no source code.

## Install (Windows 10 / 11)

1. Open the **[latest release](https://github.com/Cedar-Point-Leb/DGI-Releases/releases/latest)**
   and download `Diab-System-Setup-<version>.exe`.
2. Run it. The installer is not code-signed, so Windows may show
   **"Windows protected your PC"**. Click **More info → Run anyway**.
3. The app installs and opens. Sign in with your account.

An internet connection is required.

## Updates

The app checks for a new version when it starts and every six hours, downloads
it in the background and asks you to restart. To check right away, use
**Help → Check for updates…**

Changes to the screens themselves need no update: reopen the app, or press
**Ctrl+R**.

## Making a release (maintainer)

Releases are built and uploaded from the private source repository, never from
this one. From a clean checkout of its `main` branch:

1. Raise `version` in `apps/desktop/package.json` and commit it. Installed apps
   only take a version higher than their own.
2. From the repository root, with the GitHub CLI signed in (`gh auth login`) as
   an account that can write to this repository:

   ```bash
   pnpm install
   pnpm --filter @diab/desktop release
   ```

3. Check that the new release here has all three files: the `.exe`, the
   `.exe.blockmap` and `latest.yml`. Without `latest.yml` no installed app is
   offered the update. If an upload was cut off, delete that release and its tag
   (`gh release delete v<version> --cleanup-tag --repo Cedar-Point-Leb/DGI-Releases`)
   and run the command again.

The full notes are in `apps/desktop/README.md` in the source repository.
