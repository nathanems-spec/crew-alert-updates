# Crew Alert updates

This public repository holds **Crew Alert release APKs and the update manifest only**. The app source is not published here.

Phones running Crew Alert v1.4.2 or later check:

`https://github.com/nathanems-spec/crew-alert-updates/releases/latest/download/manifest.json`

## Publishing a future update

1. Build a signed release APK with the same SHCAD signing key (`versionCode` must go up; `versionName` is the label users see).
2. Check the APK SHA-256:
   `sha256sum Crew-Alert-vX.Y.Z.apk`
3. Write `manifest.json` (no keys or PINs):

```json
{
  "versionCode": 14,
  "versionName": "1.4.3",
  "apkUrl": "https://github.com/nathanems-spec/crew-alert-updates/releases/download/v1.4.3/Crew-Alert-v1.4.3.apk",
  "sha256": "<64-char lowercase hex of the APK file>",
  "notes": "Short release notes for the in-app dialog.",
  "minVersionCode": 13,
  "sizeBytes": 1234567
}
```

`minVersionCode` is the oldest app that may stay on “Not now.” Raise it only when an older build should be forced to update.

4. Create a GitHub Release whose tag is the version name, and attach **both** the APK and `manifest.json` (the names must match `apkUrl` and `.../latest/download/manifest.json`):

```
gh release create v1.4.3 Crew-Alert-v1.4.3.apk manifest.json \
  --repo nathanems-spec/crew-alert-updates \
  --title "Crew Alert v1.4.3" \
  --notes "Short release notes."
```

Phones fetch `latest/download/manifest.json`, then download `apkUrl`. The app verifies the SHA-256 and that the APK is signed with the same Crew Alert certificate before opening Android’s Install screen. Updates are never installed silently.
