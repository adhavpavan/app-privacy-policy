# Remote-IO — Privacy Policy

_Effective date: 4 December 2026._

Remote-IO ("the app") is a TV remote control and smart-home remote for Android, made by an independent developer
(contact: tecdroiddeveloper@gmail.com).

## In short
Remote-IO does **not collect, sell or share** any personal data. There is no account, no advertising and no
analytics. The app talks only to devices on your own home network, and only when you use it. The one exception is
crash reports: if the app crashes, a technical report goes to Firebase Crashlytics (Google) so we can fix it (§4).

## 1. What the app processes and where
| What | Why | Where it goes |
|---|---|---|
| Your devices (TVs, IR remotes, lights, plugs, scenes), pinned apps, saved channels, settings | To remember your setup | Stays on your phone (and in your own Android backup, if you use it) |
| Pairing keys and tokens (TV pairing, Hue, the Daikin adapter key, Home Assistant access token) | To reconnect without pairing again | Encrypted on your phone with Android's hardware-backed keystore; **never backed up or shared** |
| Button presses, text you type for the TV, apps you open | To control your TV | Sent directly to your TV over your Wi-Fi |
| Voice search | To search on your TV by voice | Your phone's speech service turns your voice into text; Remote-IO sends only the text to your TV over your Wi-Fi (see §2) |
| Photos, videos and music you pick for "Show on TV" (one file or many, as a slideshow) | To show them on your TV | Streamed from your phone to your TV over your Wi-Fi, only while they show (see §2) |
| Light, plug and AC commands | To control your home | Sent directly to the device (or your own Home Assistant server) over your Wi-Fi, or as IR from your phone |
| Crash reports | To fix bugs | Sent to Firebase Crashlytics (Google) when the app crashes or hits a serious error (§4). A copy of the last crash also stays on your phone; you can e-mail it from About |

Remote-IO has no servers. Apart from crash reports, none of the above is sent to the developer or to any third party
by the app.

## 2. Permissions
### Local network, Wi-Fi state, multicast, Internet
To find your TVs, lights and plugs on your Wi-Fi and send them commands. On Android versions that ask for "local
network" or "Nearby devices" access, the same purpose applies.

### Transmit IR
On phones with an infrared emitter, to send IR signals to your TV or air conditioner. IR is one-way; nothing is
received.

### Microphone (voice search)
Asked only when you first tap the mic in voice search. Remote-IO listens only while the voice sheet is open and you
have tapped the mic. The audio is handled by your phone's speech service (for example Google's speech recognition,
which is part of your phone and has its own privacy policy); Remote-IO receives only the recognised text and sends
that text to your TV over your Wi-Fi. Remote-IO does not record, store or send any audio. You can deny the
permission and type your search instead.

### Photos, videos and music (Show on TV)
You choose files with Android's photo picker or file picker, which gives Remote-IO access only to the files you pick
(no storage permission is used). While a file is showing, the app makes it available to your TV over your home
Wi-Fi; nothing is uploaded to the internet, and access ends when you stop showing.

### Foreground service and wake lock (media playback)
While a video or song plays on your TV from your phone, Remote-IO runs a media-playback service with a visible
notification so the TV can keep streaming when you leave the app. It stops when playback ends or you tap Stop.

### Notifications (optional)
For the notification remote you can turn on in Settings, and for the "Showing on TV" playback notification.

Remote-IO does not request location, contacts, camera, storage, accessibility or advertising ID access.

## 3. Backups, sharing your setup, feedback
- Android may include your device list and settings in your own device backup, under your control. Pairing keys and
  tokens are excluded.
- **Share setup** creates a QR code or file with your TVs, remotes, lights, scenes and labels only when you tap it;
  you choose who receives it through Android's share sheet. Pairing keys and the Home Assistant token are not
  included.
- If you e-mail us (help or a crash report), we receive what you send and use it only to answer you.

## 4. Third-party services
- **Google Play In-App Review and In-App Updates** (Google Play services), under
  [Google's privacy policy](https://policies.google.com/privacy). Remote-IO receives no personal data from them.
- **Your phone's speech service** for voice search (see §2), provided by your phone or its maker.
- The devices you control (TVs, lights, Home Assistant) are your own; their makers' policies apply to them.
- **Firebase Crashlytics** (Google), crash reporting, under
  [Google's privacy policy](https://policies.google.com/privacy) and the
  [Firebase privacy information](https://firebase.google.com/support/privacy). When the app crashes or hits a
  serious error, it sends a report: what went wrong in the code (stack trace), the app version, the phone model,
  Android version, free memory and disk space, and a random installation ID that Crashlytics creates. It contains
  no name, e-mail, location, contacts, device list, TV names, photos or anything you type. Reports are kept by
  Firebase for 90 days. Crash reporting is on only in the version from Google Play.
No advertising or analytics SDK is included.

## 5. Sharing and selling
We do not sell, rent or share personal data. We do not have any to share.

## 6. Children
Remote-IO is not directed at children and collects no data from anyone.

## 7. Keeping and deleting data
Everything is stored on your phone. Uninstalling the app, or Settings › Apps › Remote-IO › Clear storage, deletes it.
Crash reports are deleted by Firebase after 90 days. They are not linked to you, but if you want them deleted
sooner, e-mail tecdroiddeveloper@gmail.com with the approximate date of the crash and your phone model, and we will
delete the matching reports.

## 8. Security
Pairing keys and tokens are encrypted with Android Keystore. Remote-IO uses the encryption each device supports
(for example TLS for Samsung, LG, Google TV, Hue and Daikin, and AES encryption for Gree air conditioners) on
your local network.

## 9. Changes
If this policy changes, the new version is published at this address with a new effective date.

## 10. Contact
tecdroiddeveloper@gmail.com
