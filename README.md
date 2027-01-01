# Plaud Transfer While Recording

**Can a Plaud device move a finished recording off the device while it is still recording the next one?**

That is the whole question behind this repo. If you record continuously all day, the device segments the audio into roughly five-hour files. The practical hope is obvious: when one segment closes, it should start uploading — so transcription can begin hours before you finally stop recording for the day.

## The verdict

**No — not on the pin and card line.**

On the Plaud NotePin S, the original NotePin, Plaud Note, and Plaud Note Pro, there is no documented or supported way to transfer a completed file to the app or cloud while another recording is in progress. Every official transfer mechanism Plaud describes is gated on the recording being finished and the device being idle:

- Transfer guides open with **“after recording.”**
- Note Pro Auto-transfer moves only **“completed recordings”** — its comparison footnote says: *“After each recording ends, Auto Transfer moves it.”*
- The original NotePin's direct-to-cloud feature, **“Sync to cloud while charging,”** is explicitly defined as operating when the device is *“charging **and not recording**”* — Plaud calls that state “idle.”

No official page describes a just-closed five-hour segment transferring while the next segment records. The observed behaviour — nothing reaches the app until a full Stop — is exactly what the documentation predicts.

The one Plaud product that does upload as you record is a different device entirely: **Plaud One** (earbuds + case), whose case uploads over built-in 4G/eSIM in real time. The pins and cards do not do this.

## What was tried

This is a documentation-and-sources study, not a firmware hack:

1. Read Plaud's official transfer guides for the NotePin S, original NotePin, Plaud Note, and Note Pro / Flow Edition, line by line, for any mid-recording path.
2. Checked every named transfer mechanism — standard Bluetooth (BLE), Wi-Fi Fast Transfer, Note Pro background Auto-transfer (iPhone only), original NotePin sync-while-charging, and Private Cloud Sync — for its stated preconditions.
3. Checked the five-hour split specifically: Plaud's developer docs, a Wirecutter review of the NotePin S, and the Merge recordings feature.
4. Checked pause vs. stop: pause exists only in the mobile app, only for app-started recordings, and is presented as an in-session state of the *same* file — never as a finalise-and-sync step.
5. Cross-checked Plaud's own live product comparison table, which lists “Upload to cloud while charging” only in the original NotePin column — not for the NotePin S.

Full sourced findings, version conditions, conflicting-source notes, and the “could not verify” list are in [REPORT.md](REPORT.md).

## Practical workarounds

- **Scheduled short stops:** stop and immediately restart at natural breaks, open the app after each stop so that chunk transfers, then recombine later with Plaud's Merge recordings feature.
- **Two-device rotation:** Plaud supports binding multiple devices to one account and library. One records while the other is stopped and syncing — though only one bound device connects to the app at a time, so syncing is still sequential.
- **Overnight dock sync (original NotePin only):** sync-while-charging plus Private Cloud Sync uploads the day's files hands-free on the charger — end-of-day, not incremental.

## Related work

This extends the device-behaviour research in [plaud-notepin-ble](https://github.com/nbeitelman1/plaud-notepin-ble) — the Bluetooth side of the same hardware story.

## License

MIT — see [LICENSE](LICENSE).
