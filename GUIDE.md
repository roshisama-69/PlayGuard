# PlayGuard user guide

[Overview](README.md) · [Installation](#installation) · [Scene skips](#scene-skips) · [Watch Party](#watch-party) · [3D video](#3d-video) · [Audio](#audio) · [Sharing](#share-timings) · [Controls](#controls) · [Troubleshooting](#troubleshooting)

## Installation

Download from this repository’s **Releases → Assets**, not the repository download button. Keep your current installation until you have verified the new one.

### Windows · 1.4.5

1. Download `PlayGuard-x86-64.exe` and verify it against the release checksum. The executable does **not** have a publisher signature. Do not turn off security protections to run it.
2. Run it on a compatible 64-bit Windows system. It unpacks bundled playback components into your local user profile on first launch. Allow disk space there.
3. Choose **Open video** or drag a file onto the player. Choose several files to make a playlist.
4. To update, close the old player and run the new executable. Keep your data and preferences in place.

### Android · 1.4.8 beta 5

1. Download `PlayGuard-Android.apk`. The same package supports phones, tablets and compatible Android-based TVs and sticks. It includes ARM64, ARMv7, x86 and x86-64 builds. The declared minimum is Android 5.0 with compatible graphics drivers. Use a current, supported operating system for online features.
2. Open the package on the device. If needed, allow installation from the trusted file manager you are using, then turn that permission back off. Some TVs restrict installation. Non-Android TV operating systems cannot install this package.
3. Select **Open** for one video, or grant video access for the automatic library. Where available, limited access shows only the files you select. The library uses the system media index and does not require setting up folders.
4. Connect a supported USB drive or SD card. Indexed titles appear under **USB & SD**. If a video is missing, use **USB → Open in system picker** or open the file with PlayGuard from the device's file manager.
5. Install a signed update over the current app. Uninstalling can erase personal timings, saved positions and settings.

### Verify the files

Compare the SHA-256 of your downloaded file with the same name in `SHA256SUMS.txt` attached to the release. A mismatch means you should not run the file. A matching hash checks integrity; it does not prove a publisher’s identity. On Windows, the built-in `Get-FileHash` command can calculate SHA-256. On Android, use a trusted file verification feature or verify before transferring the file.

| Build | SHA-256 |
| --- | --- |
| Windows 1.4.5 | `9efef6526fdf9a998cddb91b07d5d1b5000a1325058964ba4887524d47b20557` |
| Android 1.4.8 beta 5 | `5c39aebcabf810cd507d095251e3c553b9e4f2b8a04d2e3d57dd81718e106108` |

Android signing certificate SHA-256: `a9327f79d9955915062265520354d8fe7489873f93b2473dd26ef131c7904e6d`. This identifies the signer and is **different** from the file checksum.

## Scene skips

**Want to skip an adult scene without editing the film?** Open **Timings**. If a matching interval is already verified, leave **Both** and **Skip marked scenes** on. Otherwise mark it yourself:

1. Set **Start** just before the scene and **End** where you want playback to continue. Type the times or pause at each boundary and select **Use current**. Example only: `00:18:12` to `00:18:46`. Use real boundaries, not the example, when saving.
2. Choose **Add interval**. You can edit or delete personal intervals. The progress bar marks active skips. The player normally pads each interval by 0.5 seconds before and 0.25 seconds after.
3. Use **Skip all** for every interval in the selected sources. Use **Skip selection** to check only the scenes you want skipped. Unchecking one interval does not cancel an overlapping interval that is still active.
4. Disable **Skip marked scenes** to watch everything. This does not erase your list. To check a boundary, preview it privately before watching with others.

| Timing source | Intervals used during playback |
| --- | --- |
| **Local** | Personal timings plus deliberately imported or paired timings |
| **Database** | Verified community timings for a matching edition |
| **Both** | The two lists together; this is the normal startup selection |

**Review is automatic.** Eligible personal edits are queued after 60 seconds without further edits and may be sent later if offline. An administrator can verify an interval, or matching submissions from three distinct contributors can verify it. Repeating the same submission yourself does not add votes. Use **Report → Confirm** to flag just one interval. Reporting does not instantly remove it. If you do not want to skip that scene, use **Skip selection**. [Details and privacy](PRIVACY.md).

Different releases can have different opening logos, edits or frame rates. PlayGuard uses cleaned titles and runtime, and can compare small visual fingerprints for some local files. A different resolution alone does not mean a different cut, but matching is not guaranteed.

## Watch Party

1. Each viewer opens their own copy of the same cut. Everyone needs internet access. No one needs to upload a movie.
2. In **Watch Party**, one viewer selects **Create party** or **Create a private party**. On a narrow Android screen, look in **Settings**.
3. Send the key privately. Up to 11 other viewers can enter it and select **Join party**. Wait for the viewer count to update.
4. Anyone can play, pause, seek or change speed. A skip triggered by one viewer can move everyone. Agree on which intervals to skip before starting. Volume, mute, audio language, subtitles, audio effects and picture settings remain personal.
5. Choose **Leave party** to disconnect. Network delays and buffering can temporarily affect synchronization.

If matching fails, check runtime and edition first. For direct streams, open the same server item on each device. Streams do not support scene fingerprint checks and may not match a different file.

## 3D video

This is simulated depth from a 2D image, not a reconstruction of a second camera angle. It starts off.

- **Windows:** open **Video → 3D Video**, enable 3D and choose a layout.
- **Android:** open **Settings → Picture & 3D → 3D video** and choose a layout. Choose **Off** to return to 2D.

| Mode | Use it with |
| --- | --- |
| Red / cyan | Red/cyan glasses on a standard display |
| Red / blue | Matching glasses; fewer colors are preserved |
| Side by side | A compatible display or headset set to left/right mode |
| Top and bottom | A compatible display or headset set to over/under mode |

Start with low **Depth**. Use **Swap eyes** if depth looks inverted. If you see two images, enable the matching display mode. Anaglyph modes change color by design. Turn 3D off if viewing is uncomfortable.

**Export:** choose **Export 3D video** on Windows or **Export full 3D movie** on Android. Select a new destination. The original is unchanged. **The export is full length, including scenes marked to skip.** It is not a filtered copy. Windows creates an MKV up to 1080p and 30 fps. Android creates an MP4, copies the first compatible AAC track if available and otherwise may produce a silent file. Subtitles are not included. Keep the app open and allow space for a temporary copy. Android export requires a local video and a supported encoder.

## Audio

On Windows open **Audio**. On Android use **Settings → Audio & effects**, or tap the headphones and choose **Volume & effects**.

- **Normalize / Dialogue normalize:** reduces the difference between quiet speech and loud scenes. It processes the whole mix, not a separate voice track.
- **3D Depth / 3D sound:** adds a stable sense of space without sweeping the sound from left to right. It works independently of 3D video.
- **Volume:** both builds reach 200%. Start below 100% and raise gradually. Boost is intended for quiet material; high levels can distort or damage hearing. Defaults are 75% on Windows and 85% on Android.
- **Tracks and timing:** choose a language from the audio tracks. Use the subtitle menu to switch tracks, add a subtitle file, turn captions off or adjust timing. Only tracks supplied with the video, stream or external file can be selected.

## Share timings

Open **Timings → Share** on Windows or **Timings → Share timings** on Android.

- **One movie or the whole collection:** choose the current video or all personal timings. Send the generated code privately. The receiver pastes it and chooses **Import timings**. Codes work across networks; a large library makes a long code. They contain timing data, not video.
- **Paired devices on the same network:** create a group on one device, send its pairing key privately and choose **Join group** (or **Join with the key above**) on the other. While paired players are open on the same network, they exchange personal timing libraries automatically. The network must permit local multicast. Leave the group to stop pairing.

Shared entries appear in **Local** and **Both**. They do not become public verification votes. A timing code, a pairing key and a Watch Party key serve different purposes.

## Controls

### Windows

| Action | Control |
| --- | --- |
| Open videos / playlist | `Ctrl+O` / `Ctrl+L` |
| Play or pause / full screen | `Space` / double-click or `F` |
| Go backward or forward | `←` / `→`; set each distance in **Seek intervals** |
| Volume / mute | `↑` / `↓`, mouse wheel / `M` |
| Open Timings / mark start / mark end | `Ctrl+Shift+T` / `Ctrl+[` / `Ctrl+]` |
| Change audio / change subtitles / toggle captions | `B` / `V` / `Shift+V` |
| Load subtitles / adjust delay | `Ctrl+Shift+S` / `G` or `H` |
| Adjust audio delay | `J` or `K` |
| Jump to a time / step one frame | `Ctrl+T` / `E` |
| Playback speed / normal speed | `+` or `−` / `=` |
| Aspect ratio / crop / zoom | `A` / `C` / `Z` |
| Save a snapshot | `Shift+S` |
| Set a session bookmark / return to it | `Ctrl+F1` through `Ctrl+F10` / the corresponding function key |
| Show all shortcuts / options | `?` / right-click |

Drag the playback bar’s ends to resize it. Drag the left or top grip of the Timings panel to adjust its width or height. The panel size is remembered. If a seek takes a moment, PlayGuard tries to hold the previous frame while the decoder catches up.

### Android phones and tablets

Tap once to show controls. Use **Play/Pause** in the center; tapping the picture does not pause it. Use the headphones for audio, the caption icon for subtitles and the gear for Settings. Swipe horizontally to seek. Swipe vertically on the left for brightness or on the right for volume.

Tap **Rotate** next to the bottom-right framing button to switch orientation, or double-tap the video. Tap the framing button to cycle **Fit → Fill → Stretch**. Fit keeps the whole picture, Fill crops the edges, and Stretch may change proportions. Hold it for more ratios. Quick framing resets custom zoom and crop.

Use **Settings → Controls** for jump distances and bar width. **Settings → Playback** includes speed, jump to time, chapters, frame stepping, snapshots and picture-in-picture where supported. Select multiple files in a compatible picker to build a playlist.

### TVs and remote controls

Use the arrows and **OK** to move and select. With controls hidden, Left and Right seek. Up, Down or OK brings back the controls in remote mode. Menu opens Settings; Back hides controls or leaves playback. If arrows change volume rather than moving focus, return to Home, then choose **Library** or **More**, then **Settings → Controls → TV / remote navigation** and reopen the app.

### Resume

When you reopen an unfinished video, choose **Resume** within 10 seconds, dismiss it with **×**, or let it expire. Normal opening does not force a jump. On Android, choosing a Continue Watching card explicitly resumes. An external playback app can also supply its own start position.

## Direct streams on Android

Choose PlayGuard in a compatible media server app’s external-player settings. Request a direct HTTP or HTTPS video stream instead of a network file path. If the app does not list PlayGuard, select **Open stream** on Home or under **More / Library** and enter an authorized, direct video or playlist URL, not the server homepage. Prefer HTTPS. Keep the link private.

Opening a compatible stream does not sign you in to a server or browse its library. Returning the watch position depends on the calling app. Reopen expired links from that app. Subtitles require embedded tracks or compatible same-origin links. Seekable on-demand video with a usable duration supports more controls than live video. A usable title enables community matching; unnamed streams do not automatically submit personal timings. Protected subscription streams and sources requiring separate authentication headers are not supported.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| An interval plays instead of skipping | Check the master switch, selected source, checkbox, edition and whether the stream can seek. Try **Both** and refresh verified timings. |
| A scene is skipped unexpectedly | Try **Skip selection**. Check for overlapping personal, imported and verified entries. In a party, check other viewers’ skips too. |
| A file or drive is missing | Confirm the device can read it, check video access, then open the file directly. A missing thumbnail does not mean a video cannot play. |
| Resume is missing | Check the file still exists and is accessible, and that you stopped before the end. A different file or server item may have a different resume record. |
| Party members drift apart | Check the edition, network and buffering. Rejoin with matching copies. |
| A stream fails | Get a fresh link from the server app. Try a seekable direct stream and check that its certificate is trusted. |

Android is a beta. Device graphics, storage, audio routing and codecs vary. Testing has included an Android 10 emulator with touch and remote layouts, virtual removable storage, and simulated server handoffs. This is not physical-device certification or a guarantee for every TV, drive, stream or codec.
