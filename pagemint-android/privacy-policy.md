# Privacy Policy — Pagemint for Android

Effective date: 2026-12-15

**In short:** Your files stay on your phone. Pagemint has no account and no servers of ours, and shows no ads. The
only data that leaves your phone is crash reports (Firebase Crashlytics) and Google's own diagnostics for the
on-device document scanner and text recognition (ML Kit). We never sell or share your data.

This policy explains how Pagemint: PDF Reader & Editor ("the app", "we"), package `com.techdev.pdfeditor`, handles
information on Android. Pagemint for iPhone and iPad has its own policy.

## 1. What the app uses, and where it stays
| Information | Why | Where it stays |
|---|---|---|
| PDFs and images you open, scan, create or edit | To show, edit, convert and save them | On your phone: in Pagemint's library (app storage) or, for files you open in place or folders you add, where they already are. Android only gives Pagemint the files and folders you pick in its file picker |
| Text recognized in scans | To make scans searchable and copyable | Made on your phone by Google's ML Kit text recognition. The images and the text are not sent to us or to Google |
| Saved signatures and stamps | To sign documents again | On your phone, encrypted with a key kept in the Android Keystore. Not included in backups |
| PDF passwords you choose to remember | To open those files without typing the password | On your phone, encrypted with an Android Keystore key, this phone only. Not included in backups |
| Library list, recent files, bookmarks, settings | To remember your files and choices | On your phone |
| Home-screen widgets, Quick Settings tile, shortcuts | To show recent files and open tools | Read on your phone. With App lock on, widgets and shortcuts hide file names |
| Purchases (Pagemint Pro) | To unlock Pro features | Handled by Google Play. We receive no payment details; the app only learns whether Pro is active |
| Crash reports | To find and fix crashes | Sent to Firebase Crashlytics (Google), see §3 |

We do not collect your name, e-mail address, contacts, location, photos or the contents of your files. We do not use
the advertising ID.

## 2. Permissions
- **Internet and network state**: for Google Play (purchases, in-app review and updates), ML Kit model downloads
  through Google Play services, and crash reports. Pagemint has no server of its own.
- **Biometrics** (optional): for App lock and the optional check before using a saved signature. Android checks your
  fingerprint, face or screen lock; the app only learns whether it succeeded.
- **No camera permission**: the document scanner runs inside Google Play services, which asks for the camera itself.
  Scans are made on your phone.
- **No storage or photo permission**: Pagemint uses Android's file picker (Storage Access Framework) and photo
  picker, which give access only to the files, folders and photos you choose. You can remove a folder's access in
  Pagemint or in Android settings at any time.
- **Open with / Share to Pagemint**: when you open or share a file with Pagemint from another app, the file is read on
  your phone (and copied into Pagemint if you save it there). Nothing is uploaded.

## 3. Third-party services
- **Firebase Crashlytics** (Google), in release builds: when the app crashes or hits an error, it sends a crash report
  with the error and stack trace, the device model, Android version, app version and a per-installation identifier.
  Reports never contain file names, file contents or passwords. Google's privacy policy:
  https://policies.google.com/privacy · Firebase: https://firebase.google.com/support/privacy
- **Google ML Kit** (document scanner and text recognition, through Google Play services): processing happens on your
  phone. Google's ML Kit sends diagnostics to Google (device and app information, performance metrics, error codes and
  a device or installation identifier) to keep the feature working; your images and recognized text are not part of
  this. Details: https://developers.google.com/ml-kit/android-data-disclosure
- **Google Play** (billing, in-app review, in-app updates): governed by Google Play's terms and privacy policy.
- No analytics, no advertising and no tracking software.

## 4. Sharing, selling, children
We do not sell, rent or share personal information. The app is not directed to children under 13 and collects no
personal information from anyone.

## 5. Backups and exports
If you turned on Android backup for your Google account, Android may back up Pagemint's settings and library list;
saved signatures, remembered passwords and other secrets are excluded. Files you export or share go only where you
send them.

## 6. Keeping and deleting data
Everything Pagemint keeps is on your phone. Deleted files stay in Pagemint's Trash for 30 days (you can change this to
7 days) and are then removed; previous versions of edited files are kept 7 days. To remove everything: Android
Settings › Apps › Pagemint › Storage › Clear storage, or uninstall the app. Files you opened in place or in added
folders stay where they are. To ask for deletion of crash reports linked to your installation, e-mail us (§9); we will
ask Google to delete them. Crashlytics keeps reports for up to 90 days.

## 7. Security
Secrets (signatures, remembered passwords) are encrypted with keys in the Android Keystore. Crash reports travel over
HTTPS. Edits are written to a temporary file, checked, and only then replace the original.

## 8. Changes
We update this page when the app changes; the effective date is at the top.

## 9. Contact
support@burrowbit.com
