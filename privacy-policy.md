# Vaultica Privacy Policy

_Last updated: 26 December 2026_

Vaultica is a password manager and authenticator for Android. This policy explains what information Vaultica handles, where it is stored, and who can see it.

**In short:** your passwords, passkeys and two-factor codes stay on your phone, encrypted. We do not run servers, we do not have accounts, and we cannot see your data. If you turn on Google Drive backup, an encrypted copy goes to your own Google Drive, and only you can unlock it.

## 1. Information stored on your device

Vaultica stores the following on your phone, in its own private storage:

- logins you save: website or app name, username, password, notes and similar fields
- passkeys you create with Vaultica
- two-factor authentication (2FA) secrets and their labels
- your settings and vault profiles

Your vault is encrypted on the device. The encryption key is protected by the Android Keystore and can only be used after you unlock with your fingerprint, face or device PIN, pattern or password.

Vaultica never receives your fingerprint or face data. Android handles biometric checks and only tells Vaultica whether they succeeded.

## 2. Information we collect

**None.** Vaultica has no analytics, advertising, tracking or crash-reporting tools. We have no servers and no Vaultica accounts. Nothing you store in Vaultica is sent to us.

## 3. Google Drive backup (optional)

If you turn on Google Drive backup:

- You sign in with your Google account. Vaultica asks only for permission to use a hidden app folder in your Drive (`drive.appdata`). Vaultica cannot see or change any of your other Drive files.
- Before upload, your backup is **encrypted on your phone** with a key only you hold. Google, and we as the developers, cannot read it.
- Your Google account email is stored on your phone so Vaultica can show which account is connected. It is not sent to us.
- Backups are uploaded automatically or when you tap Back up now. They count toward your Google storage.
- You can stop backups and delete the backup from Drive at any time in Vaultica's settings. You can also remove Vaultica's access in your Google Account under Security → Third-party apps with account access.

Google's handling of your Google account is covered by [Google's Privacy Policy](https://policies.google.com/privacy).

## 4. Password autofill and passkeys

When you turn on Vaultica as your autofill service or passkey provider:

- Android tells Vaultica which app or website is asking for a login, so Vaultica can suggest the right one.
- Matching happens on your phone. Nothing is sent over the network.
- Vaultica fills a login only after you unlock with your fingerprint, face or device PIN.
- When you sign in to an app, Vaultica may remember that app's name and signing certificate next to the login, so it can suggest that login next time. This record stays on your phone and goes into your encrypted backups. You can see and remove these links on each login's details screen.
- Vaultica does not read the screen or record what you type.

## 5. Website icons

To show website icons in your vault, Vaultica downloads them from Google's public favicon service (`www.google.com/s2/favicons`). That request includes the **website's domain name** (for example `example.com`). It never includes your username, password or any other vault data.

## 6. Permissions Vaultica uses

| Permission | Why |
|---|---|
| Camera | To scan QR codes when adding a 2FA account. Images are processed on the phone and never stored or sent anywhere. |
| Biometric / fingerprint | To unlock your vault and confirm fills. |
| Notifications | To tell you when a backup fails or you need to reconnect Google Drive. |
| Internet | For Google Drive backup and website icons only. |

Vaultica also blocks screenshots and screen recording of its screens to protect your data.

## 7. Export, import and sharing

You can export your vault as an encrypted Vaultica backup file or as a plain CSV file. **A CSV file is not encrypted**: anyone who gets it can read your passwords. You choose where an exported file goes, and once it leaves the app, you control it. Importing reads only the file you choose.

## 8. Keeping and deleting your data

- Your vault stays on your phone until you delete items or uninstall Vaultica. Uninstalling removes all local data.
- You can also delete all data from inside the app (Settings → Restore Credentials → Delete All Data).
- To delete a Google Drive backup, turn off backup in Vaultica and choose to delete the backup, or remove Vaultica's access in your Google Account.

We cannot recover your data. We do not hold a copy of it, your encryption keys or your recovery key.

## 9. Children

Vaultica is not directed at children under 13 and does not knowingly collect information from anyone.

## 10. Changes to this policy

If this policy changes, we will update the date at the top and publish the new version at this address. Significant changes will also be described in the app's release notes.

## 11. Contact

Questions about this policy: **support@doubleivi.com**
