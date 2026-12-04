---
name: ja-devin-feature-tour
description: Make one long (about 10 min), silent, Japanese-captioned Devin feature-tour video for Japanese enterprise customers. It is split into parts (e.g. basics, Devin Review, Automations, On-call, Security, Apps, Bots), records only the real Devin UI and real results, and is built with the natt-cog/devin-demo-videos _kit and delivered as a PR. Use when asked for a multi-feature walkthrough video with part cards.
---

# Japanese silent Devin feature tour (multi-part, about 10 min)

The reference build is `videos/02-devin-feature-tour/` in `natt-cog/devin-demo-videos`: 7 parts, 9:44, 4K60 + 1080p60, no audio track.
Copy that folder's `capture.mjs`, `merge.py` and `make_spec.py` as the starting point.
For a single feature use `ja-devin-feature-tutorial`; for a 1–3 min overview use `ja-devin-overview-video`.

## Fixed rules

- **Language:** everything on screen that we add is Japanese (title, part cards, captions, fast-forward badge, outro), in polite form (desu/masu).
  Product names and button labels stay exactly as the UI shows them. When the product's output is in English, say so in the caption (e.g. `Devin の出力は英語` = "Devin's output is in English").
- **No audio:** no narration, music or SFX. `build.sh` is silent by default. Check with `ffprobe` that there is only a video stream.
- **UI first:** real Devin screens only. Diagrams are not proof of anything.
- **Real results only:** never fake a screen, a finding or a test pass, and never plant a bug without asking first.
  If the real outcome differs from the plan (e.g. Devin Review says "No Issues Found"), show the real outcome and tell the requester.
  To show findings, use an existing PR that really has them (we used Usagi-Bank PR #69: 4 findings, all auto-fixed).
- **Fresh recording:** record everything new, in the demo org (`natt.devinenterprise.com`, `natt-cog/*` repos), and mask emails with `MASK_TEXT`.
- **No destructive actions without approval:** don't merge, delete, archive or edit Memory unless the requester says so. List everything you leave behind (PRs, Automations, On-call responders, Apps, Bots).

## 1. Design first (send it before recording)

Write a `DESIGN.md` with a timeline table: time, part / section, what is shown, sample caption. Ask only real decisions, for example:
- Which trigger to use for Automations (we used a Slack bug report → reproduce → fix PR).
- Which repo to scan for Security (pick one that has findings, e.g. `usagi-ecommerce`).
- Which Slack channels to use for Automations and On-call.

Structure that worked:

| Element | Spec |
|---|---|
| Title card | `SPEC.title` / `subtitle` (list the parts) |
| Part card (full screen, about 3 s) | Part number (`第 N 部` = "Part N") + feature name + one line saying what is shown next (`これから、〇〇を説明します` = "Next, we explain X") |
| Section | `sec: {no: '3-2', title: '…'}`, shown in the header, not as a full card |
| Header row (always) | `SPEC.hudBar = true`: dark navy row above the UI, showing the Devin logo, a `第 N 部` ("Part N") pill, part › section, and all parts on the right with the current one underlined |
| Caption row (always) | `SPEC.capBar = true`: fixed navy row along the **bottom** edge. The UI is drawn between the header and this row, so captions never move around and never cover the input box or buttons. The fast-forward badge (`早送り`) sits at its right end |
| Outro | `SPEC.outro` / `outroSub` (e.g. `docs.devin.ai`) |

Reviewers rejected floating captions (they jumped around) and a top-right overlay (it covered PR / Automations buttons).
They also rejected putting the caption row at the top: they wanted it fixed at the **bottom**.

## 2. Prerequisites to check before recording (these blocked us)

- **Chrome:** start it with CDP on `127.0.0.1:9333`, signed in to the org. Use light mode, zoom 1.25 (`ZOOM=1.25`), and keep notifications and banners off screen.
- **Slack (Automations, On-call):** if the session has no Slack tool, have the requester sign in to Slack in the recording Chrome, then drive it through the browser.
  An enterprise admin may need to (1) re-authorize the Slack integration, (2) map the demo channels to the org, and (3) link the Slack user to the recording account.
  Without these, the Automation channel picker shows "No channels" (`チャンネルがありません`). Invite the Devin app to each channel.
  The Slack UI language is the Slack user's setting. Ask before changing it.
- **On-call:** the org's Oncall setup (Devin learns the system) has to finish **before** you post alerts. It takes 1–2 h.
  Alerts posted earlier are skipped and not retried. Choose no auto re-learning to avoid extra recurring usage.
  Label test alerts as tests (we prefixed them with `[テスト用アラート]` = "[test alert]"). Post the same alert twice to show grouping into one issue.
  Show the weekly report only on its settings screen, because creating one keeps running.
- **Apps:** the app's demo data lives in the app session; say so in the caption. Show creation, publishing, an update (v2), and using the shared preview URL (e.g. filtering).
- **Bots:** create the bot from a template (we used QA Engineer) and verify the name field really took the typed name before saving.
  A failed name input created extra bots, which we had to archive. Give the bot a real task (we had it browser-test the Automations PR), then show its report and its PR comment.

## 3. Capture

- Use one folder per part: `shots_p<N>/`. Put retakes or extra takes in `shots_p<N>_<x>/` (merged in name order).
  Each folder gets a `SOURCES.json` with the URL / session / PR for each frame range and what it proves. Never put credentials in it.
- Split `capture.mjs` into phases (`SHOTS=shots_p3 PHASE=slackpost node capture.mjs`) so one step can be re-shot.
- Every action in a caption must be a real click or typed input, checked by script. Find targets by real DOM elements and positions.
  Wait for the real UI to appear. Start each session only once; if a retry creates a duplicate, archive the duplicate.
- Keep the cursor off the text the viewer should read. Hide the recording cursor while Devin's Computer tab is being shown.

## 4. Edit (`make_spec.py` → `spec.js`)

1. Run `python3 merge.py`. It renames everything to stable keys `p<N>-<NNNN>.png` in `shots/`.
2. Run `python3 make_spec.py`. It uses these helpers:
   - `part(n, p, i)`: part card.
   - `sec(p, i, '1-4', '実装')`: section (`実装` = "Implementation").
   - `at(p, i, cap=…, hold=…)`: caption and hold time.
   - `skip(p, a, b)`: cut frames.
   - `ff(p, a, b, cap)`: fast-forward range with the fast-forward badge (`早送り`).

   It also moves a badge reset that lands on a skipped beat to the next kept beat.
3. Settings that worked: `speed: 4`, `cps: 48`, `maxZoom: 1.4`, `pollRunMax: 1.6`, `chapterHold: 3.0`, `introHold: 2.4`, `capArrows: False`, `hudBar: True`, `capBar: True`.
4. Captions: one line, about 30 characters, describing only what is on screen. Use real numbers from the screen (e.g. "all 39 tests passed", "15 open findings").
   No marketing words ("revolutionary", "seamless", ...). Hold key results for 2.5–3.6 s.
5. Shorten Devin's wait time to about 1.5–2.5 s, and keep idle time under 3 s.
6. Edit-only fixes: change `make_spec.py` and rebuild. Don't re-record.

## 5. Check before the full build

Run from `videos/`:
```sh
node _kit/tools/render.mjs 02-devin-feature-tour --count       # total frames (60 fps)
node _kit/tools/render.mjs 02-devin-feature-tour --timeline    # part start/end, section and badge times
node _kit/tools/render.mjs 02-devin-feature-tour --frames 2000,9000,33000 --out /tmp/chk --workers 2
```
- Check stills of the header, the caption row, part cards, input boxes and the badge, at a few frames in every part.
- **Transition glitch:** we once had a ~1 s flash of the Devin UI between the title and part 1's card. After later part cards, the previous part's last screen flashed before the new one.
  Using `--timeline`, render frames every few frames across each card's start and end, and confirm the card goes straight to that part's own first screen.

## 6. Build and export

```sh
SEG=1000 WORKERS=4 bash _kit/tools/build.sh 02-devin-feature-tour   # about 2 h for 10 min of 4K on a Mac
```
- `SEG` renders and encodes 1,000 frames at a time, so the disk doesn't fill up.
  If the disk gets close to full (`TypeError: Failed to fetch`), clean up first. With no render running, delete the leftover Puppeteer profiles (about 360 MB each): `rm -rf "$(getconf DARWIN_USER_TEMP_DIR)"puppeteer_dev_chrome_profile-*`.
- The 4K output is about 170 MB, but GitHub's per-file limit is 100 MB. Re-encode it with two passes:
  ```sh
  for p in 1 2; do o=/dev/null; [ $p = 2 ] && o=/tmp/4k.mp4
    ffmpeg -v error -y -i 02-devin-feature-tour.mp4 -c:v libx264 -preset slow -b:v 1250k -pass $p -passlogfile /tmp/p4k \
      -tune animation -g 120 -pix_fmt yuv420p -color_primaries bt709 -color_trc bt709 -colorspace bt709 -an -movflags +faststart -f mp4 $o
  done && mv /tmp/4k.mp4 02-devin-feature-tour.mp4
  ```
  This gives about 90 MB for 9:44. The 1080p file is about 43 MB.
- Verify the result:
  ```sh
  ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate -show_entries format=duration -of compact <file>
  ```
  Expect one `video` stream (no `audio`), 3840×2160 or 1920×1080, `60/1`, and the expected duration.

## 7. Deliver

- Open one PR on `natt-cog/devin-demo-videos`. Include `capture.mjs`, `shots_p*/`, `merge.py`, `make_spec.py`, `spec.js`, `DESIGN.md`, `README.md`, both MP4s, and `poster.png`.
  Push large MP4s in their own commit. The `README.md` should have the part table with the real results and PR links, plus the per-part retake phases.
- Send the 1080p file in chat with the length. List any leftover demo resources. Don't merge without approval.
