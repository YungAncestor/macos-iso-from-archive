# macOS ISO/DMG Builder (Apple + archive.org)

**⚠⚠⚠ 100% AI CODE, NO HUMAN REVIEW ⚠⚠⚠**

Build bootable macOS installers (`.iso` / `.dmg`) from **Apple's servers or
archive.org** — no Mac required, runs entirely on GitHub Actions.

This is a focused spin-off of [LongQT-sea/mkmaciso](https://github.com/LongQT-sea/mkmaciso).
It reuses the proven `InstallAssistant.pkg → createinstallmedia → ISO/DMG`
conversion, but adds a **second data source**: when Apple has removed a build
from its catalogs, the tool falls back to the community archive on
archive.org (mirrored by
[khronokernel/macOS-Actions-Sync](https://github.com/khronokernel/macOS-Actions-Sync)).

## Why

Apple only serves recent builds. Once a newer build ships, older installers are
pulled from `swcdn.apple.com` and `softwareupdate` can no longer fetch them.
archive.org keeps the original `InstallAssistant.pkg` files (identical bytes,
verified `xar` header), so builds from ~late-2024 onward remain downloadable.

## How it resolves a build

1. **Direct URL** *(optional)* — if you supply an `InstallAssistant.pkg` URL,
   it is validated (must be a real Apple `xar` pkg) and used directly.
2. **Apple first** — query the sucatalog (`swscan.apple.com`) for the requested
   version/build across `release` / `beta` / `seed` channels.
3. **archive.org** — if Apple no longer serves it, search
   `install-assistant-<major>.x` (release) / `.x.beta` (beta) for major
   14 / 15 / 26 / 27.

archive.org filenames are **not uniform** (some carry a build like
`26.7(25G227)`, some don't like `26.5.2`). The filename is used **only to
match** your request — it is **not trusted** as the version. The authoritative
version/build is read from the built image's `SystemVersion`
(`ProductVersion` + `ProductBuildVersion`) and used for the output filename,
e.g. `26.0_25A5279m.dmg.img`.

The downloaded pkg is installed with `installer -pkg` and converted with
`createinstallmedia` + `hdiutil` exactly as upstream does.

## Usage (GitHub Actions)

1. Fork this repo, open **Actions → Build macOS ISO/DMG → Run workflow**.
2. Fill in:
   - **version** – `26`, `Tahoe`, `15`, `Sequoia`, …
   - **build** *(optional)* – `25A5279m`, `24B91`, `26.0B1`, `26.5.2`; empty = latest.
   - **channel** – `release` (default) / `beta` / `seed`.
   - **format** – `iso` (VMs) / `dmg` (USB).
   - **pkg_url** *(optional)* – a direct `InstallAssistant.pkg` URL. It is
     validated (must be a real Apple `xar` pkg) before the 14–17 GB download;
     the version/build is then read from the built image.
3. Download the artifact when it finishes.

## Usage (local, on a Mac)

```bash
./mkmaciso-archive 15 iso "" release 24B91   # Sequoia 15.1.1 via archive.org
./mkmaciso-archive 26 dmg                      # latest Tahoe from Apple
./mkmaciso-archive --help
```

Arguments: `[VERSION] [FORMAT] [OUTPUT_PATH] [CHANNEL] [SPECIFIC]`.

## Notes & limits

- Runs on `macos-15-intel` (createinstallmedia is macOS-only).
- archive.org covers roughly late-2024 → present; older builds may be lost.
- archive.org is blocked in mainland China; GitHub-hosted runners are unaffected.
- macOS 10.7–10.11 are not available through archive.org — use upstream mkmaciso.

## License

GPLv3 — same as upstream, whose conversion code this derives from.
