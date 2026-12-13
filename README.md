# morphe-alarmy

Automated GitHub Actions builder for patched **Alarmy** (`droom.sleepIfUCan`, `arm64-v8a`) APKs using [Morphe CLI](https://github.com/MorpheApp/morphe-cli) and [Fluffy Patches](https://github.com/rabilrbl/fluffy-patches).

## Build Configuration

- **App (`Alarmy-Morphe`):** [rabilrbl/fluffy-patches](https://github.com/rabilrbl/fluffy-patches), `arm64-v8a` APK (split `.xapk` merged and unused ABIs stripped), applying **`Unlock Premium`**.
- **Stock APK resolution:** Uses the verified stock `26.32.1` `.xapk` (hosted on pre-release `stock-v26.32.1`, because APKMirror skipped `26.32.1`), and automatically falls back to **APKMirror** whenever `fluffy-patches` updates to a newer Alarmy version hosted on APKMirror. Stock APK signing certificate is verified against `sig.txt`.
- **CLI fallback:** Always tries upstream [MorpheApp/morphe-desktop](https://github.com/MorpheApp/morphe-desktop) first, and automatically falls back to `morphe-desktop-2.6.3-all.jar` hosted on pre-release `cli-fallback` if GitHub's CDN fails on upstream CLI assets.
- **Signing:** Signed with a private `morphe.keystore` stored in GitHub Actions Secret `MORPHE_KEYSTORE_B64` (never committed to Git).
- **Schedule:** The `CI` workflow checks daily (`16:00 UTC` / `21:30 IST`) for new `rabilrbl/fluffy-patches` releases and builds automatically when an update is available.

## Obtainium Setup (Android)

Uninstall any Play Store copy of Alarmy first (to avoid signature conflicts), then add this repository in **Obtainium**:

- **App source URL:** `https://github.com/Mr-T-443/morphe-alarmy`
- **Release options:** Keep **Include prereleases** **OFF** (so Obtainium ignores the `stock-*` pre-release) and **Fallback to older releases** **ON**.
- **Version detection:** Turn **Use release date as version string (pseudo-version)** **ON**.
- **APK selection → Filter links by regex:**
  ```
  alarmy-morphe-.*arm64-v8a\.apk
  ```
- Tap **Add**, then **Install**.

## Manual Trigger

- **Check & build only if patches updated:** Open **Actions → CI → Run workflow**.
- **Force rebuild:** Open **Actions → Build Modules → Run workflow**.
