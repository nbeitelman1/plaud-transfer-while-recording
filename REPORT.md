# Plaud Transfer While Recording — Full Report

By Nathan Beitelman — January 1, 2027.

Question: can a Plaud device transfer an already-completed recording file to the phone app (and then to Plaud cloud) while a new recording is in progress? This report answers it from official Plaud documentation and credible secondary reports.

Read date for all sources: 2027-01-01. Flags: **verified live** = read directly on the live page; **index** = read via web-index fetch/search.

## Summary

**No — on the Plaud NotePin S (and the original NotePin, Plaud Note, and Plaud Note Pro) there is no documented or supported way to transfer a completed file to the app/cloud while another recording is in progress. Every official transfer mechanism Plaud describes is gated on the recording being finished / the device being idle.** Plaud's own wording is consistently “after recording,” Auto-transfer moves only “completed recordings,” the Note Pro comparison footnote says “After each recording ends, Auto Transfer moves it,” and the one direct-to-cloud feature in the pin line — the original NotePin's “Sync to cloud while charging” — is explicitly defined as operating “when the NotePin is charging **and not recording**, it is in ‘idle’ mode.”

No official page was found that says in so many words “you cannot transfer file A while recording file B” on the NotePin S, and no source was found describing a just-closed 5-hour segment transferring while the next segment records. The observed behaviour reported by continuous recorders (nothing reaches the app until a full Stop) is exactly what the official documentation predicts. Confidence: **high** that simultaneous transfer is not a supported feature on current firmware/docs; it cannot be proved a universal negative for every firmware version.

The **only** Plaud product with official as-you-record upload is a different device, **Plaud One** (earbuds + charging case), whose case uploads over built-in 4G/eSIM in real time (“Direct cloud sync”). That contrast underlines that the pins/cards do not do this.

Key model difference that matters for workarounds: the **original NotePin has “Sync to cloud while charging” (direct Wi-Fi → Plaud Cloud, no phone, but only while charging and not recording); the NotePin S does not** — verified live in Plaud's own S-vs-NotePin comparison table. Conversely, **background Auto-transfer exists only on Plaud Note Pro / Note Pro Flow Edition, on iPhone only** — and even there it only moves completed recordings after they end.

## Findings

### 1. Can completed files transfer while a new recording is in progress? Or must recording be stopped/paused?

**Official sources — no simultaneous transfer; transfer is a post-recording step (index):**

- NotePin S transfer guide opens: “**After recording** on Plaud NotePin S, your audio is saved to the device automatically. Connect to the Plaud App to transfer files and start transcription.” Recordings are “stored locally on the device. Connecting to the Plaud App over Bluetooth triggers an automatic transfer.” Identical “after recording” framing and logic for the original NotePin and for Plaud Note.
  - https://support.plaud.ai/hc/en-us/articles/53640104184985-Transfer-Files (NotePin S)
  - https://support.plaud.ai/hc/en-us/articles/50841410865049-Transfer-Files (NotePin)
  - https://support.plaud.ai/hc/en-us/articles/50828234295577-Transfer-files (Plaud Note)
- Note Pro Auto-transfer is defined as moving **“completed recordings”**: “Auto-transfer moves completed recordings to the Plaud App in the background when your device is nearby.”
  - https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files (index)
- Plaud's device-comparison page, footnote for the Note Pro's Auto Transfer: “**After each recording ends, Auto Transfer moves it to the Plaud app** to free up storage. Auto Transfer must be enabled in the Plaud app and is currently available on iPhone only.”
  - https://www.plaud.ai/pages/plaud-device-comparison (index)
- The strongest explicit statement is for the original NotePin's cloud sync: “**When the NotePin is charging and not recording, it is in ‘idle’ mode. During this time**, the NotePin automatically connects to the configured wireless network and uploads the recording files directly to the Plaud Cloud.”
  - https://support.plaud.ai/hc/en-us/articles/11681029415439 (index)

**Interpretation:** Nothing in Plaud's documentation contemplates exporting a closed file while the device is in recording state. The transfer file-list/export flow is presented only for finished recordings, and the one idle-state feature names “not recording” as a precondition. A brief **pause** is not a finish (see §4).

### 2. How transfer actually triggers: Bluetooth vs Wi-Fi, app foreground, charging/idle, settings

| Mechanism | Devices | Trigger / requirements | App must be open? |
|---|---|---|---|
| Standard Bluetooth (BLE) transfer | NotePin S, NotePin, Note, Note Pro — all | Open Plaud App and connect the device; transfer then starts automatically, no tap needed. File is deleted from the device after successful transfer. | Yes — you must open the app and connect (except Note Pro iPhone Auto-transfer, below) |
| Fast Transfer (Wi-Fi) | All of the above | After Bluetooth connection, tap the **Fast Transfer** prompt (upper-right), follow prompts to switch Bluetooth → Wi-Fi; “**Keep the Plaud App open until the transfer completes**”; app then switches back to Bluetooth. For large recordings. | Yes, explicitly foreground/open |
| Auto-transfer (background Bluetooth) | **Note Pro and Note Pro Flow Edition only, iPhone only** | Note Pro: Plaud App **v3.23.0+** and firmware **v1.6+**, turn on Transfer to App → Bluetooth Transfer → Auto-transfer. Flow Edition: App **v4.0.x+**, off by default. iPhone Settings → Apps → Plaud → Location = **Always** (so the app can detect the device in background; Plaud says it doesn't store location). Android: no Auto-transfer — open the app and connect. Phone restart/low battery can pause it; reopen app once to resume. | No (iPhone only, conditions at left) |
| Sync to cloud while charging (direct Wi-Fi → Plaud Cloud, bypasses phone) | **Original NotePin only** | Newest firmware; configure a **2.4 GHz only** Wi-Fi network in the app; turn on “Sync to cloud while charging”; **Private Cloud Sync must be on**. Fires only when **charging AND not recording (idle)**. Files then appear in App and Plaud Web. | No — device uploads itself, but only when idle/charging |
| Private Cloud Sync | All (app-level, not device transfer) | Settings → Workspace → Private Cloud Sync → Enable. This is the **phone-app → cloud** leg after a file has reached the app: “New recordings sync automatically after capture.” Optional “Sync on Wi-Fi only” delays that leg until Wi-Fi. It does not pull files off a recording device. | n/a |

Sources: device transfer guides in §1; Auto-transfer conditions and troubleshooting — https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files and https://support.plaud.ai/hc/en-us/articles/59529485170201-Auto-transfer-isn-t-working-on-Plaud-Note-Pro (index); sync-while-charging — https://support.plaud.ai/hc/en-us/articles/11681029415439 (index); Private Cloud Sync — https://support.plaud.ai/hc/en-us/articles/63429909571993-Private-Cloud-Sync (index).

Technical notes / minor source disagreement on Fast Transfer:
- Plaud's current support guides for NotePin S / Note say Fast Transfer requires phone Wi-Fi on and phone + device “on the same Wi-Fi network,” while the original NotePin user guide and Plaud's developer SDK describe the device **opening its own Wi-Fi hotspot** that the phone joins. Likely model/firmware-version differences in implementation; in both accounts it is a manual, in-app, keep-the-app-open flow. SDK: Wi-Fi Fast Transfer is “~10x faster than BLE transfers,” `PlaudDeviceAgent` “opens the hotspot, starts and ends the session.”
  - https://docs.plaud.ai/plaud-embedded/android-sdk (index)
- No “device must be charging” requirement exists for Bluetooth/Fast Transfer. Charging matters only for the original NotePin's idle cloud-sync feature (above). No idle requirement is stated for Bluetooth/Fast Transfer other than the recording being finished.

### 3. The 5-hour cap / auto-split: seamless continuation? Can the just-closed file transfer then?

- **That recordings are capped/segmented at 5 hours is corroborated, but mostly by non-official or developer sources, not by a consumer support article:**
  - Plaud's official developer docs: “**Plaud devices will record up to 5 hours. Recordings longer should be broken up.**” — https://docs.plaud.ai/plaud-embedded/android-sdk (index). (Same sentence in the iOS SDK docs.)
  - Wirecutter's NotePin S review (syndicated): Plaud “allows you to record until the NotePin S's battery dies, but **it segments the recordings into five-hour chunks that you can later merge** into a single file or summary.” — https://couponmaestro.com/plaud-notepin-s-review-can-a-note-taking-ai-bracelet-really-make-you-more-productive/ (index, secondary)
  - Note the separate, official **import** limit — files imported into the app/web are capped at 5 hours and longer imports are split — is a different mechanism and should not be conflated with on-device segmentation.
- **Seamless continuation:** The Wirecutter account implies recording continues into the next chunk until the battery dies (NotePin S is rated up to 20 hours continuous), and Plaud provides a **Merge recordings** feature (App v4.0.x+) to recombine split files afterwards — https://support.plaud.ai/hc/en-us/articles/63429952625177-Merge-recordings (index). No official source was found that explicitly promises gapless/zero-loss continuation at the split point — treat “seamless” as **user/review-reported, not officially guaranteed**.
- **Can the just-closed chunk transfer at the split point while recording continues? No evidence that it can, and the official model says it should not be expected to.** No Plaud page describes segment-level transfer mid-session; all transfer triggers in §2 require a finished recording / connected idle device, and Auto-transfer is described as acting “after each recording ends.” If the 5-hour split truly closed a *transferable* file while recording continued, the Note Pro's background Auto-transfer would be the only mechanism that could even in principle pick it up — Plaud does not claim it does, and field observation from all-day recording is that nothing arrives until a full Stop. **Flagged as: not officially addressed; observed/reported behaviour = no.**

### 4. Pausing briefly vs fully stopping; NotePin S vs original NotePin vs Plaud Note

- **Pause (official, index):** On NotePin S, NotePin, and Note Pro alike, pause/resume exists **only in the Plaud Mobile App, and only for a recording that was started from the app**: “If you need to pause during a session, start the recording from the Plaud Mobile App… On the recording screen, tap **Pause**… Pausing and resuming are available through the Plaud Mobile App only.”
  - https://support.plaud.ai/hc/en-us/articles/53639943108761-Start-Recording (NotePin S, index)
- Pause is presented as an in-session state of the *same* recording (resume continues the same recording screen/file); no Plaud source says pausing closes, finalises, or syncs the file, and every transfer description requires a completed recording. **Conclusion: a brief pause should not be expected to trigger a sync — only a full Stop finalises a file and makes it transferable.** This specific pause→sync question is not addressed verbatim by Plaud; the conclusion is an inference from the official pause + transfer docs, labelled as such.
- **Model differences that matter here:**
  - **NotePin S vs original NotePin:** S adds a tactile record button and short-press Press-to-Highlight (original has neither highlight nor a click button). Transfer logic is otherwise identical — **except** the original NotePin alone has “Sync to cloud while charging”; the S does not (see §2/§5). Secondary reviews explicitly call this an S “downgrade” (below).
  - **Plaud Note (card):** Same Bluetooth/Fast-Transfer, open-the-app model as the pins; no Auto-transfer, no sync-while-charging listed for it.
  - **Plaud Note Pro / Flow Edition:** The only models with background Auto-transfer (iPhone only, version conditions in §2) — still only for completed recordings, after they end.
  - **Plaud One:** The outlier — real-time 4G upload while recording (see §5).

### 5. Official statements on recording + transferring simultaneously / background sync

Directly on point, all official (index unless noted):

1. Original NotePin idle definition — “When the NotePin is charging **and not recording**, it is in ‘idle’ mode. During this time, the NotePin automatically connects to the configured wireless network and uploads the recording files directly to the Plaud Cloud.” — https://support.plaud.ai/hc/en-us/articles/11681029415439
2. Plaud's settings index lists that feature for one model only: “**Cloud sync while charging, for Plaud NotePin**” — no equivalent entry for NotePin S, Note, or Note Pro. — https://support.plaud.ai/hc/en-us/articles/61003109244953-What-can-I-adjust-on-my-Plaud-device
3. Note Pro background sync scope — “Auto-transfer moves **completed recordings** to the Plaud App in the background when your device is nearby” (iPhone only). — https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files
4. “**After each recording ends, Auto Transfer moves it** to the Plaud app…” — https://www.plaud.ai/pages/plaud-device-comparison
5. **Verified live:** On Plaud's NotePin S product page Compare table (S vs original NotePin), the “File transfer options” row reads, for the NotePin S column, only “Bluetooth (BLE 5.2) / Wi-Fi (2.4GHz),” while the original NotePin column adds “**Upload to cloud while charging**.” Read live 2027-01-01 at https://www.plaud.ai/pages/plaud-notepin-s — **verified live**.
6. The simultaneous-upload capability Plaud *does* advertise belongs to Plaud One: “**Recordings upload to the cloud over 4G as you record**… the built-in eSIM uploads your recordings to the cloud in real time” (Direct cloud sync, in Plaud One's settings under Recording; transcription still starts when you stop). — https://support.plaud.ai/hc/en-us/articles/63149626951833-How-do-recordings-upload-and-what-happens-if-the-connection-drops

**User-reported corroboration (secondary, index):**
- NotePin S review FAQ: “**Does the NotePin S sync by itself? No. You open the Plaud app to transfer each recording.** Automatic transfer in the background exists on the Note Pro, with an iPhone.” It also cites an r/PLAUDAI buyer (September 2026) calling the S “actually… a downgrade” on syncing “since the older NotePin could upload while charging.” — https://ai-note-takers.com/plaud/notepin-s/
- Independent comparison review: “only the base NotePin is listed with uploading while it charges… Upload while charging: Yes (setting) | [NotePin S:] Not listed,” checked against plaud.ai 2026-11-16. — https://www.laxis.com/blog/plaud-notepin/

### 6. Workarounds if simultaneous transfer is impossible (brief)

- **Scheduled short stops (the practical fix):** Stop and immediately restart at natural breaks (or every 1–2 hours rather than waiting for the 5-hour split), open the app after each Stop so that chunk transfers (use Fast Transfer for large chunks, app kept open), then recombine later with Plaud's Merge recordings feature. Transcription/AutoFlow rules can only act after a chunk has uploaded.
- **Two-device rotation:** Plaud officially supports binding multiple devices to one account, with all recordings landing in the same library and sharing one plan — https://support.plaud.ai/hc/en-us/articles/62147790266905-Can-I-use-multiple-Plaud-devices-with-one-account (index). Alternate devices so one records while the other is stopped and syncing/charging. Caveat: only one bound device connects to the app at a time, so syncing is still sequential. An original NotePin is the better “off-duty” device because it can then dump straight to cloud on its charger (idle) without the phone.
- **Overnight dock sync (original NotePin only):** Enable “Sync to cloud while charging” + Private Cloud Sync so the day's files upload over home/office 2.4 GHz Wi-Fi while charging — hands-free, but still end-of-day, not incremental.
- **If true real-time upload is a hard requirement, it means leaving the pin line:** Plaud One's Direct cloud sync is Plaud's only as-you-record upload (different form factor, 4G coverage dependent), otherwise a phone-based live-transcription recorder is the usual substitute. No user source was found describing a reliable trick that makes a NotePin S transfer mid-recording.

## Could not verify

- **No explicit official sentence** was found stating “NotePin S cannot transfer a file while recording,” nor any official description of what happens at the exact 5-hour split point (gap/gapless, file closure, transfer eligibility). The “no mid-recording transfer” conclusion rests on converging official framing (after-recording / completed-only / idle = not recording), the absence of any contrary feature, secondary reviews, and independent field observation.
- **Pause → sync:** not addressed verbatim by Plaud; concluded “no” by inference from official pause (same-session, app-only) and transfer (completed-recordings-only) docs.
- **Conflicting secondary source:** one review site's spec table (MightyGadget) credits *both* NotePin and NotePin S with “upload to cloud while charging.” This conflicts with Plaud's live product comparison (verified live, §5.5), Plaud's support index (NotePin only), and two independent reviews — treated as erroneous/outdated.
- **Fast Transfer topology** (same Wi-Fi network vs device hotspot) differs between Plaud's current support guides and its user guide/SDK; likely varies by model/firmware. Not material to the main question.
- Regional/firmware variation is possible for sync-while-charging (some user reports describe it as present only on certain regional NotePin variants and as flaky); the official article itself only conditions it on newest firmware + 2.4 GHz Wi-Fi + Private Cloud Sync on.

## Sources

Official Plaud (index, read 2027-01-01 unless noted):
- NotePin S — Transfer Files: https://support.plaud.ai/hc/en-us/articles/53640104184985-Transfer-Files
- NotePin — Transfer Files: https://support.plaud.ai/hc/en-us/articles/50841410865049-Transfer-Files
- Plaud Note — Transfer files: https://support.plaud.ai/hc/en-us/articles/50828234295577-Transfer-files
- Note Pro / Flow Edition — Transfer files (Auto-transfer, versions): https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files
- Auto-transfer isn't working on Plaud Note Pro: https://support.plaud.ai/hc/en-us/articles/59529485170201-Auto-transfer-isn-t-working-on-Plaud-Note-Pro
- How to enable “Sync to cloud while charging” (NotePin, idle definition): https://support.plaud.ai/hc/en-us/articles/11681029415439
- What can I adjust on my Plaud device? (feature listed for NotePin only): https://support.plaud.ai/hc/en-us/articles/61003109244953-What-can-I-adjust-on-my-Plaud-device
- NotePin S — Start Recording (pause app-only): https://support.plaud.ai/hc/en-us/articles/53639943108761-Start-Recording
- Plaud One — How do recordings upload (Direct cloud sync, as-you-record): https://support.plaud.ai/hc/en-us/articles/63149626951833-How-do-recordings-upload-and-what-happens-if-the-connection-drops
- Device comparison (Auto Transfer footnote): https://www.plaud.ai/pages/plaud-device-comparison
- NotePin S product page, Compare table (upload-while-charging only in NotePin column): https://www.plaud.ai/pages/plaud-notepin-s — **verified live**
- Private Cloud Sync: https://support.plaud.ai/hc/en-us/articles/63429909571993-Private-Cloud-Sync
- Merge recordings: https://support.plaud.ai/hc/en-us/articles/63429952625177-Merge-recordings
- Multiple devices on one account: https://support.plaud.ai/hc/en-us/articles/62147790266905-Can-I-use-multiple-Plaud-devices-with-one-account
- Plaud Dev API, Android SDK (5-hour recording, Wi-Fi Fast Transfer ~10×, hotspot): https://docs.plaud.ai/plaud-embedded/android-sdk

Secondary / user-reported (index, read 2027-01-01):
- Wirecutter NotePin S review, syndicated (5-hour chunks, merge): https://couponmaestro.com/plaud-notepin-s-review-can-a-note-taking-ai-bracelet-really-make-you-more-productive/
- AI Note Takers, NotePin S review (no self-sync; Reddit “downgrade” report): https://ai-note-takers.com/plaud/notepin-s/
- Laxis, Plaud NotePin review (upload-while-charging: NotePin only): https://www.laxis.com/blog/plaud-notepin/
