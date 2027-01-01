# PlayGuard privacy and sharing

[Overview](README.md) · [User guide](GUIDE.md) · [Security](SECURITY.md)

**Playing a file locally does not mean the app is offline.** Local movies stay on your device. PlayGuard can contact its timing service automatically when you open a video and can submit eligible personal timings without a separate contribution button.

## What stays on the device

- Playback preferences, per-video resume positions and personal skip lists are stored locally. Cached community intervals can also be available offline.
- Android Home uses the system media index and the video access you grant. Thumbnails are loaded locally. Continue Watching can store file references, names, durations and watch dates for up to 80 unfinished items. A file picker can give continuing access to the individual documents you select.
- The timing service does not receive the video or audio file, raw video frames, full local file paths or your entire device library. A snapshot or export is saved to a destination you choose.

## What can leave the device

| Event | Information involved |
| --- | --- |
| Open a video or refresh timings | Movie and release identifiers, approximate duration and, for some local files, compact visual fingerprints to match different encodes. A contributor reference fingerprint can be retained for subsequent matches. These identifiers can reveal what you watch; they are not anonymous. |
| Add or edit a personal skip | After 60 seconds without further edits, eligible timings are automatically queued for review. When online, the service can receive the cleaned title, runtime, start and end times and a persistent contributor identifier. The operator can inspect pending entries. |
| Report an interval | The selected interval, source, movie information and contributor information can be sent for review. Reporting is not a verification vote. |
| Use Watch Party | The relay handles room membership, playback state, position, rate and matching identifiers or proofs. Anyone with the key may be able to join and control playback. An active skip can move the entire group. Individual volume, audio and caption choices are not synchronized. |
| Pair nearby devices | Paired players can exchange all personal timing lists on the same network while open. Pair only with trusted people. |
| Send a timing code | The code includes timing data and movie identifiers. Anyone you give it to may keep a copy. It is not a movie file. |
| Open a stream on Android | The media server receives playback requests. The app may use a direct URL containing private access information during playback. PlayGuard does not put the link in its saved library or timing submissions. The originating app, system, clipboard or keyboard may separately handle it. |

Network services can also see connection information such as IP addresses. No PlayGuard account is needed to play a local file. This is not a promise that an online session is anonymous.

## What your controls mean

- **Local**, **Database** and **Both** choose which intervals affect playback. They do not switch off automatic matching or review submissions. Turning skipping off does not switch off network access either.
- New unverified timings are not included in the public verified list. An administrator or three matching contributors can verify a timing. Direct sharing with a code or a paired device is separate from public verification.
- Removing a personal interval does not necessarily remove a verified entry, an earlier submission or copies already shared. A local edit made offline may sync when connectivity returns. No fixed server-retention or remote-deletion period is promised here.
- To avoid network contact, use local files and keep PlayGuard offline. Do not enter sensitive timings if you do not want them submitted later. For streams without a usable title, personal edits are not automatically submitted for review.
- Revoke video access in device settings when needed. Clearing app data or uninstalling may erase your local history and personal timings. It does not recall copies held elsewhere.

**Keep private:** movie filenames, screenshots of sensitive scenes, stream URLs, party keys, pairing keys and timing codes. Do not paste them into public issue reports.
