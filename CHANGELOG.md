# Changelog

## [1.2.0] - 2026-11-30

One-click use, and vendor updates inside the 8.2 line no longer stop the script. The actions, their defaults and the switches are unchanged from 1.1.0.

### Added

- One-click launchers next to the script: `一键去广告.cmd` asks for administrator rights once, lists the Keep switches with a short Chinese description (type their numbers and press Enter; Enter alone or 15 seconds without input keeps none), stops the client if it is running, runs `-Install -Interactive`, starts the client again and prints a Chinese summary of what changed, what was kept and how to undo. `撤销.cmd` runs `-Uninstall -Interactive` the same way. They find the script by their own folder, work from paths with spaces, `&` or Chinese characters, and never download anything. The release zip keeps their Chinese file names.
- `-Interactive`, used by the launchers together with `-Install` or `-Uninstall`.
- Version family `8.2.*`. On an 8.2 build other than the tested 8.2.1.102, every version-agnostic action still runs (placeholders, the write-deny entry, firewall rules, registry values, the service start type, notification settings, browser policy, hosts). Actions pinned to a file build wait as `PEND` with one summary line `new version X: N pinned edit(s) pending adaptation (ids)`. `PEND` is not a failure, so `-Install` still registers the watch task. In this script those are the two `-StubAdVideos` stubs when the video files changed, and `-PatchCoreAsar`.
- Automatic re-pinning of vendor edits on a new build of the family: when every anchor of an edit matches exactly its count on the new file and the post-checks pass (asar read-back, XML well-formedness, a JS syntax check when node is available), the new sha256 is recorded in `learned-pins.json` in the state folder and the edit runs, with the usual backup and undo. Byte patches re-pin only with `allowRepin: true`. In this script the only vendor edit, the experimental `-PatchCoreAsar`, is marked `buildPinned` and is never re-pinned, not even on 8.2.1.102 (a `core.asar` that changed under the same version number fails as drift and nothing is written), because it already crash-loops the client on 8.2.1.102.
- New-version notice: the first watch run on a version outside the tested set writes one `NOTICE` line to `history.log`; if you created `notify.cmd` in `%ProgramData%\AppDebloat\baidunetdisk` yourself, it is called once with the app name and version. The script ships no notification endpoint.
- Attribution: a "Built with app-debloat" badge, a short Acknowledgements and Citation section in the README, and `CITATION.cff` with a reference to [app-debloat](https://github.com/SanJerry007/app-debloat). The script's first line names the engine version that generated it.
- `.gitattributes` keeps CRLF line endings for the `.cmd` launchers.

### Changed

- Concise docs: the README keeps the tagline, quick start, the table of default blocks and Keep switches, limitations and citation; the full option reference, watch mode, undo, side effects and FAQ moved to `docs/how-it-works.md`.
- Regenerated with app-debloat 1.8.1.
- `-Apply`, `-Install` and `-Auto` refuse only versions outside `8.2.*` (exit code 2); `-Force` treats such a version as a new build of the family. The watch task writes a `REFUSED` line to `history.log` for them.
- The watch task's history line ends with `PENDING: <ids>` while actions wait for adaptation.

### Notes

- Upgrading from 1.1.0: run `-Install` again with your switches, or double-click `一键去广告.cmd`. A double click saves only the Keep switches picked in its menu; options added on the command line before (such as `-RemoveStagedUpdate`) are dropped from the watch task, while their applied changes stay.
- Tested version: still only 8.2.1.102. On this machine a dry run with every option except `-PatchCoreAsar` plans 0 changes over the 1.1.0 install.

## [1.1.0] - 2026-11-30

Keep only the core. Sign-in, browsing files, upload, download (offline and in-client BitTorrent downloads included), share links and sync stay; every other feature and the client's own changes to the system are blocked by default. Options are now mostly Keep switches that keep one feature. In-window ads are not removed in this release: the edit of the UI bundle that would hide them makes the client crash-loop, so it ships off as an experimental option.

### Changed

- Now default: the voice plugin and local OCR folders (`module\SpeechSDK`, `module\AiEngine`), the seven sync-space overlay identifiers and their CLSIDs, the inbound block for the built-in BitTorrent/P2P engine, the toasts of the BaiduNetdiskService push channel, the "baidunetdisk" right-click entry, the Open With and Default Apps entries, and the Chrome and Edge policy block of the bundled extension.
- `-MuteNotifyService` is split: turning off the push channel's toasts is a default (`-KeepNotifications` keeps them), and the placeholder on the bundled installer `BaiduNetdiskService.Msixbundle` is the option `-BlockNotifyInstaller`.
- The dry run lists what each Keep switch would keep and what each option would enable.

### Added

- Default actions: delete the client's autostart Run value `BaiduYunGuanjia` and the This PC link to its namespace folder `{679F137C-3162-45da-BE3C-2F9C3D093F64}` (under HKCU `MyComputer\NameSpace` and `Desktop\NameSpace`) on every run that finds them, which once installed means at sign-in and every 6 hours. The Run value `BaiduYunDetect` of the web download hand-off is not touched.
- Default action: placeholder directories `module\BrowserEngine\module\asar\core.asar.new` and `core.asar` that make the loader ignore signed UI hot updates, an update path that bypasses the installer. Vendor UI fixes stop arriving with them.
- Default action: the client's own Windows toasts (AppUserModelID `百度网盘`) are turned off together with the push channel's; `-KeepNotifications` keeps both.
- Options, off by default: `-StubAdVideos` (empty read-only stubs for the two local pre-roll ad videos) and `-BlockGameHosts` (hosts entries for `wan.baidu.com` and `gamedelivery.baidu.com`).
- Experimental option, off by default, do not use: `-PatchCoreAsar` (an edit of the UI bundle `core.asar` that hides in-window ads; see In-Window Ads below).
- Keep switches: `-KeepAiRuntime`, `-KeepSyncOverlays`, `-KeepInboundP2P`, `-KeepNotifications`, `-KeepContextMenu`, `-KeepBrowserExtension`, `-KeepOpenWith`, `-KeepAutostart`, `-KeepThisPcEntry`.
- README: the side effects of the defaults, each with the Keep switch that avoids it (the "Managed by your organization" banner in Chrome and Edge, sync-space status icons, right-click upload, autostart of the sync space and auto-backup, seeding to BT peers, transfer-complete toasts, the Open With and Default Apps entries).

### In-Window Ads

**Not Removed Yet.** The ads, upsells and AI entry points in the main window stay in 1.1.0.

**What Was Tried.** They are drawn by `module\BrowserEngine\resources\core.asar`, the Electron UI bundle, from `pan.baidu.com` data, so the bundle is the only place to remove them. Static analysis found no check of it (all Electron fuses off, embedded asar integrity included; the loader in `app.asar` loads it without a check; no digest of it is stored anywhere in the install tree). Action A-30 adds one `<style>` element to `index.html` that hides ad elements by their own class names and makes display-only changes in `renderer.js`, `31.js` and `38.js`. It was tested on a copy of the archive.

**Live Result.** On 2026-11-30, with the edited archive installed, `BaiduNetdiskUnite.exe` crash-looped after sign-in, and it did so even when only one entry was edited. With the original archive the client is stable. The client appears to check the whole archive, somewhere in its encrypted stores or native code, and that check has not been located.

**What Ships.** A-30 is the experimental option `-PatchCoreAsar`, off by default, with its evidence downgraded to hypothesis. Do not use it on 8.2.1.102. If it was applied, `-Uninstall` restores the archive byte for byte from the backup taken before the edit. It keeps the limits of the patching rule: from 1.1.0 the script may edit vendor UI files on your machine (with a backup, a sha256 pin and an undo), but it never unlocks paid or VIP features, never changes anything the client sends to payment, cashier, license or login endpoints, and modified vendor files never leave your machine. With `-PatchCoreAsar` off, no default action edits the content of a vendor file.

### Removed

- Options `-RemoveSpeechSdk`, `-RemoveAiEngine`, `-RemoveOverlays`, `-BlockInboundP2P`, `-HideContextMenu`, `-CleanOpenWith` and `-BlockBrowserExtension`: their blocks are defaults now. `-MuteNotifyService` is gone too; it is split (see Changed).

### Notes

- Still options, off by default: `-RemoveStagedUpdate` (it cannot be undone), `-BlockGameHosts` (a machine-wide hosts edit) and, until a real upload, download and reboot have passed with them applied, `-DisableUtilityService`, `-BlockBugReport`, `-BlockDiagnoseUpdater`, `-BlockOfficeAddinPolicy`, `-BlockNotifyInstaller`, `-RemoveAiMsix` and `-StubAdVideos` (which also needs one video preview).
- The 1.0.0 actions keep their types, targets and levers; only whether they run by default changed. Only version 8.2.1.102 is supported.
- With the original `core.asar` the client signs in and stays stable. One upload and one download with the 1.1.0 defaults applied are still to be run.
- Upgrading from 1.0.0: run `-Install` again with the 1.1.0 switches. The 1.0.0 option names no longer exist; passing one stops the script before anything runs, and the new `-Install` replaces the saved `options.json`. A Keep switch does not undo a block that is already applied: run `-Uninstall` first, then `-Install` with the Keep switch.

## [1.0.0] - 2026-11-25

First release, for Baidu Netdisk 8.2.1.102 only.

### Added

- `BaiduNetdiskDebloat.ps1`, generated by [app-debloat](https://github.com/SanJerry007/app-debloat): dry run by default, `-Apply`, `-Install` (re-apply at logon and every 6 hours through the task `BaiduNetdiskDebloat-Watch`) and `-Uninstall` (replays the journal in reverse).
- Default actions: block the client updater `AutoUpdate\Autoupdate.exe` and the kernel updater `kernelUpdate.exe` with same-named placeholder directories, deny writes to the `AutoUpdate` folder for the current user, outbound firewall rules for `crashpad_handler.exe` and the log uploader `HelpUtility.exe`, and placeholder directories for the Office add-in DLLs `YunOfficeAddin.dll` and `YunOfficeAddin64.dll`.
- Options, all off by default: `-RemoveStagedUpdate`, `-RemoveSpeechSdk`, `-RemoveAiEngine`, `-DisableUtilityService`, `-BlockBugReport`, `-BlockDiagnoseUpdater`, `-BlockOfficeAddinPolicy`, `-RemoveOverlays`, `-BlockInboundP2P`, `-MuteNotifyService`, `-RemoveAiMsix`, `-HideContextMenu`, `-CleanOpenWith`, `-BlockBrowserExtension`.
- Version check: `-Apply`, `-Install` and `-Auto` refuse any version other than 8.2.1.102 (exit code 2) unless `-Force` is given.
- `docs/how-it-works.md`: launch chain, gates, re-install vectors, cross-app hijacks, evidence levels, durability tests and known limitations.
