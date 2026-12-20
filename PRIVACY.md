# Privacy policy: Notiva

Effective: 20 December 2026 (version 1.5)

## What the app keeps
- Your notes: text, handwriting, pictures and files you add, folders, tags and link lists.
- Your choices: theme, colours, background, layout, link and lock settings.
- Locks: passwords and PINs are not stored as written. The app keeps only a code (hash), and locked notes are encrypted (AES-256-GCM) with a key made from the password or PIN.
- Fingerprint locks: your fingerprint never reaches the app. Android checks it and only then lets the app use a key kept in the phone's secure hardware (Android Keystore).
- Password recovery (optional): your answer is not stored; it can only unlock the sealed copies of your passwords.

## Where it is kept
- Everything stays on your phone. There is no account and no server; nobody else sees, collects, sells or shares your notes.

## Backups
- A backup is a file you save where you choose (phone, SD card, Drive …). It is always encrypted with the password you set.

## Internet and updates
- The app uses the internet only to read a public file (`version.json` in this repository) to see whether a new version is out, and, when you tap **Update now**, to download the new APK from this repository's Releases through Android's download service. None of your data is sent.
- The app never installs anything by itself. You install the downloaded file with the phone's own installer.
- Links in your notes open in your browser only when you tap them.

## Permissions
Internet (update check and download only), fingerprint (only when you use a fingerprint lock or app lock), vibration. Files and pictures are reached only through the picker you open yourself.

## Contact
Questions: open an issue in this repository.
