# Releasing Cropvia

Installers live in the public repository **codedbyzee/cropvia-releases**, which holds no code. The
source stays private in codedbyzee/cropvia. The 3B website links to the installers here and uploads
nothing to its own server.

## Each release

1. **Raise the version** in `tauri.conf.json`, e.g. `1.1.2` → `1.1.3`. A published version is never
   replaced.
2. **Write what's new** in `scripts/release-notes.md` (one line per change). It becomes the release's
   "In this version".
3. **Build** on the Mac: `npm run dist --mac --windows --linux` (or `npm run dist --all` for the store
   packages too). The installers land in `release/installers/`.
4. **Make the draft**: `npm run release`. It uploads the four installers under fixed names to a
   **draft** release `v1.1.3` here. Only you can see the draft; running it again replaces the draft.
5. **Test** the files from the draft.
6. **Publish** the draft here → Releases. The website's download buttons now give this version.
7. **3B admin** → Products → Cropvia → Downloads → set **Latest version** to `1.1.3`. The app's
   update check reads it and tells people a new version is out.
8. **Stores**: send the store packages (below).

## Installers (in the 3B admin; the addresses never change)

The 3B website switches its Cropvia download buttons to these addresses by itself once the first
release is published here, and takes the old .rpm and AppImage buttons off. To set one by hand:
3B admin → Products → Cropvia → Downloads → **Installers**, paste the address into the Installer field.

| System  | Button text                       | Installer address                                                                                     |
| ------- | --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| macOS   | Mac app (Apple silicon and Intel) | `https://github.com/codedbyzee/cropvia-releases/releases/latest/download/cropvia-macos-universal.dmg`  |
| Windows | Windows installer                 | `https://github.com/codedbyzee/cropvia-releases/releases/latest/download/cropvia-windows-x64.exe`      |
| Linux   | Ubuntu, Debian (x64)              | `https://github.com/codedbyzee/cropvia-releases/releases/latest/download/cropvia-linux-x64.deb`        |
| Linux   | Ubuntu, Debian (arm64)            | `https://github.com/codedbyzee/cropvia-releases/releases/latest/download/cropvia-linux-arm64.deb`      |

`latest/download/` always gives the newest **published** release; drafts are never served. Until the
first release is published, these addresses give "Not found".

Other Linux systems (Fedora, openSUSE, ...) install the snap; there are no .rpm or AppImage files.

## App stores (same page, App stores)

| Store           | Listing address                                  |
| --------------- | ------------------------------------------------ |
| Microsoft Store | `https://apps.microsoft.com/detail/9P5KJSPGFFXK` |
| Snap Store      | `https://snapcraft.io/cropvia`                   |

## Store packages

These are not on GitHub; each goes only to its store.

### Microsoft Store (.appx)

1. With the Windows VM running: `npm run dist --appx` → `release/stores/cropvia-<version>-store-x64.appx`.
   The package version is the app's with `.0` added (`1.1.3.0`) and must be higher than the last upload.
2. Partner Center → Cropvia (Store ID `9P5KJSPGFFXK`) → new submission → Packages → upload the
   `.appx`. `store/PARTNER-CENTER.md` in the source has the listing text. Microsoft signs it.

### Snap Store (.snap)

1. Build the .deb files first (`npm run dist --deb`), then `scripts/linux/build-snap.sh` →
   `release/stores/cropvia-<version>-snap-x64.snap` and `-snap-arm64.snap`.
2. Upload both, released to every channel:

   ```bash
   snapcraft upload --release=edge,beta,candidate,stable release/stores/cropvia-<version>-snap-x64.snap
   snapcraft upload --release=edge,beta,candidate,stable release/stores/cropvia-<version>-snap-arm64.snap
   ```

## Notes

- Downloads from a public repository's releases are free and have no bandwidth limit; each file
  must be under 2 GB.
- The macOS and Windows installers are not signed yet, so first-time users see a system warning.
