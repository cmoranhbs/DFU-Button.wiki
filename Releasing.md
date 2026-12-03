# Releasing

These are the maintainer's notes for producing a signed, notarized DMG and publishing it on GitHub.

## One-time setup

### 1. Developer ID Application certificate

Only the Account Holder of an Apple Developer team can create one, or an Admin given that permission.

1. **Xcode → Settings → Accounts →** your team **→ Manage Certificates…**
2. Click **+** and choose **Developer ID Application**.
3. If Keychain is missing Apple's intermediate certificate, install **Developer ID – G2** from [apple.com/certificateauthority](https://www.apple.com/certificateauthority/).

Check it:

```bash
security find-identity -v -p codesigning
```

It should list `"Developer ID Application: Name (TEAMID)"`. A cloud-managed certificate, or one marked "Not in Keychain", can't be used by `codesign`.

### 2. Notarization credentials

Create an app-specific password at [account.apple.com](https://account.apple.com) → **Sign-In and Security → App-Specific Passwords**, then save it in the keychain:

```bash
xcrun notarytool store-credentials DFUButton --apple-id "you@example.com" --team-id "TEAMID"
```

### 3. GitHub CLI (for publishing)

```bash
brew install gh
```

```bash
gh auth login --hostname github.com --git-protocol https --web
```

## Cutting a release

1. Bump the version and build everything:

   ```bash
   VERSION=1.4 ./release.sh
   ```

   `release.sh`:
   - builds with the first Developer ID Application identity in the keychain, with the hardened runtime and secure timestamps;
   - notarizes the app (zip → `notarytool submit --wait`) and **staples** it;
   - packages a drag-to-Applications DMG with a **Licenses** folder (MIT and Apache-2.0), then signs, notarizes and staples that too;
   - verifies both with `spctl` and `stapler validate`, and prints the DMG's SHA-256.

   It reads these environment variables: `SIGN_IDENTITY`, `NOTARY_PROFILE` (default `DFUButton`), `BUNDLE_ID` (default `io.github.cmoranhbs.DFUButton`), `DEVELOPER_DIR` (default `/Applications/Xcode.app/Contents/Developer`).

2. Commit and push any changes, then publish:

   ```bash
   gh release create v1.4 build/DFU-Button-1.4.dmg --target main --title "DFU Button 1.4" --notes-file notes.md
   ```

   Use `--target main` or a full commit hash. GitHub rejects short hashes.

3. Check the published download:

   ```bash
   curl -sSL -o /tmp/dl.dmg https://github.com/cmoranhbs/DFU-Button/releases/latest/download/DFU-Button-1.4.dmg && shasum -a 256 /tmp/dl.dmg && spctl -a -t open --context context:primary-signature -v /tmp/dl.dmg
   ```

## If notarization fails

`release.sh` prints Apple's notarization log. Common causes:
- **A binary without hardened runtime or timestamp.** Check every `codesign` call in `build.sh`; they use `SIGN_FLAGS`.
- **An unsigned nested binary.** Every file in `Contents/MacOS` must be signed before the app bundle is.
- **Credentials.** Run `xcrun notarytool history --keychain-profile DFUButton` to test the profile.
