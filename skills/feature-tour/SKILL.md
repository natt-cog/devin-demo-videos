---
name: devin-feature-tour
description: Make one long (about 10 min), silent, English-captioned Devin feature-tour video split into parts (e.g. basics, Devin Review, Automations, On-call, Security, Apps, Bots). It records only the real Devin UI and real results in the user's own Devin org and repos, is built with the demo-video kit in the user's own video repo, and is delivered as a PR there. Use when asked for a multi-feature walkthrough video with part cards.
---

# Silent Devin feature tour (multi-part, about 10 min)

## 0. Ask the user first (never fall back to someone else's org or repos)

Use only the user's own accounts and repos. Ask for anything that is missing:

| Input | Example | Used for |
|---|---|---|
| Devin org URL | `https://<company>.devinenterprise.com/org/<org>` | everything recorded; `DEVIN_ORG_URL` in `capture.mjs` |
| Video repo | `<owner>/<videos-repo>` (create an empty one if needed) | the kit, captures, spec, MP4s, PR |
| Demo repo(s) | a small web app the user owns | DeepWiki, the basic flow, Review, Automations, Security, Apps, Bots |
| Slack workspace and two channels | `#<app>-bugs`, `#<app>-alerts` | Automations trigger, On-call alerts |
| Parts to include | the 7 below, or a subset | the design |
| Names and emails to hide | the recording account's email | `MASK_TEXT` |

A good demo repo is a small web app with:
- a UI change that's easy to see (e.g. a dark mode toggle) for the basic flow,
- a real bug that can be reported in Slack for Automations,
- some real security issues, so a Devin Security scan has findings.

If none of the user's PRs has real Devin Review findings, say so and show the real result. Don't plant bugs without the user's approval.

### Get the video kit into the user's repo

The kit is `videos/_kit/` (`capture/`, `src/`, `tools/`, `fonts/`, `brand/`). It has the part cards, the header row, the fixed caption row, the fast-forward badge, and the silent 4K/1080p build.
1. Ask the user where their team keeps the kit. Copy that folder into `videos/_kit/` of the user's video repo.
2. Make a video folder `videos/<NN>-<slug>/` with `capture.mjs`, `merge.py` and `make_spec.py` (sections 3–4 describe what each does).
3. Install the dependencies: `cd videos/_kit/tools && npm install`. You also need `ffmpeg`/`ffprobe` and Python 3.

Suggested parts:

| Part | Shows |
|---|---|
| 1 Basics | DeepWiki → ask the Wiki → plan → Devin implements a change and opens a PR → browser test recording |
| 2 Devin Review | run "Analyze PR" on a PR; show real findings and Devin's auto-fixes if any exist |
| 3 Automations | a Slack bug report triggers a session; Devin reproduces it, replies in the thread, and opens a fix PR |
| 4 Devin On-call | a responder watches the alerts channel, investigates a test alert, and groups a repeat alert into one issue |
| 5 Devin Security | threat model + scan → findings → Fix with Devin → PR |
| 6 Devin Apps | ask for an internal dashboard on the demo repo's data → publish → update → use the shared URL |
| 7 Devin Bots | create a Bot from a template (e.g. QA Engineer) → give it a real task (e.g. browser-test the Automations PR) → its report and PR comment |

## Fixed rules

- **Language:** everything we add on screen is English: title, part cards, header labels, captions, the fast-forward badge, and the outro.
  - Record the product UIs in English: Devin, DeepWiki (its language setting), and Slack (the Slack user's language setting; ask before changing someone's account).
  - Product names and button labels stay exactly as the UI shows them.
- **No audio:** no narration, music or SFX. `build.sh` is silent by default. Check with `ffprobe` that the file has only a video stream.
- **UI first:** show real Devin screens only. Diagrams are not proof of anything.
- **Real results only:** never fake a screen, a finding or a test pass, and never plant a bug without asking first.
  - If the real outcome differs from the plan (e.g. Devin Review says "No Issues Found"), show the real outcome and tell the requester.
  - To show findings, use an existing PR of the user's that really has them.
- **Fresh recording:** record everything new, in the user's own org and repos. Mask emails with `MASK_TEXT`.
- **No destructive actions without approval:** don't merge, delete, archive or edit Memory unless the requester says so.
  List everything you leave behind (PRs, Automations, On-call responders, Apps, Bots).

## 1. Design first (send it before recording)

Write a `DESIGN.md` with a timeline table: time, part / section, what is shown, and a sample caption. Only ask about real decisions, for example:
- Which trigger to use for Automations (a Slack bug report → reproduce → fix PR works well).
- Which of the user's repos to scan for Security (pick one that has findings).

Structure that worked:

| Element | Spec |
|---|---|
| Title card | `SPEC.title` / `subtitle` (list the parts) |
| Part card (full screen, about 3 s) | `chapter: {no: 'Part 3', title: 'Automations', sub: 'Next: start Devin automatically from an event', short: 'Automations'}` |
| Section | `sec: {no: '3-2', title: 'Report a bug in Slack'}`, shown in the header, not as a full card |
| Header row (always) | `SPEC.hudBar = true`: dark navy row above the UI, showing the Devin logo, a part pill (`SPEC.partLabel = 'Part {n}'`), part › section, and all parts on the right with the current one underlined |
| Caption row (always) | `SPEC.capBar = true`: fixed navy row along the **bottom** edge. The UI is drawn between the header and this row, so captions never move and never cover the input box or buttons. The fast-forward badge sits at its right end |
| Outro | `SPEC.outro` / `outroSub` (e.g. `docs.devin.ai`) |

Set `SPEC.partLabel = 'Part {n}'`. The default is the Japanese `第 {n} 部`.
Reviewers rejected two other layouts: floating captions (they jumped around) and a top-right overlay (it covered PR / Automations buttons).
They also rejected a caption row at the top; captions go at the **bottom**.

## 2. Prerequisites to check before recording (these blocked us)

- **Chrome:** start it with CDP on `127.0.0.1:9333`, signed in to the user's org (the user signs in on the desktop if needed). Use light mode and zoom 1.25 (`ZOOM=1.25`), and keep notifications and banners off screen.
- **Slack (Automations, On-call):** if the session has no Slack tool, have the requester sign in to Slack in the recording Chrome, then drive Slack through the browser.
  - An enterprise admin may need to (1) re-authorize the Slack integration, (2) map the demo channels to the org, and (3) link the Slack user to the recording account.
  - Without these, the Automation channel picker shows "No channels".
  - Invite the Devin app to each channel.
- **On-call:** the org's Oncall setup (Devin learns the system, 1–2 h) must finish **before** you post alerts.
  - Alerts posted earlier are skipped and not retried.
  - Choose no auto re-learning to avoid extra recurring usage.
  - Mark test alerts clearly, e.g. `[Test alert]`. Post the same alert twice to show grouping into one issue.
  - Show the weekly report only on its settings screen, because creating one keeps it running.
- **Apps:** the app's demo data lives in the app session; say so in a caption.
  Show creation, publishing, an update (v2), and use of the shared preview URL (e.g. filtering).
- **Bots:** create the bot from a template (e.g. QA Engineer). Before saving, check that the name field holds the typed name.
  - A failed name input created extra bots, which we had to archive.
  - Give the bot a real task (e.g. browser-test the Automations PR), then show its report and its PR comment.

## 3. Capture

- Use one folder per part, `shots_p<N>/`. Put retakes in `shots_p<N>_<x>/`; they are merged in name order.
- Each folder gets a `SOURCES.json` with the URL / session / PR for each frame range and what it proves. Never put credentials in it.
- Split `capture.mjs` into phases (`SHOTS=shots_p3 PHASE=slackpost node capture.mjs`) so one step can be re-shot.
- Every action named in a caption must be a real click or input, checked by the script.
  - Find targets by real DOM elements and positions.
  - Wait for the real UI to appear.
  - Start each session only once; if a retry creates a duplicate, archive it.
- Keep the cursor off text the viewer should read. Hide the recording cursor while Devin's Computer tab is shown.

## 4. Edit (`make_spec.py` → `spec.js`)

1. `python3 merge.py` renumbers everything into `shots/` as stable keys `p<N>-<NNNN>.png`.
2. `python3 make_spec.py` uses these helpers:
   - `part(n, p, i)`: part card.
   - `sec(p, i, '1-4', 'Implementation')`: section.
   - `at(p, i, cap=…, hold=…)`: caption and hold time.
   - `skip(p, a, b)`: cut frames.
   - `ff(p, a, b, cap)`: fast-forward range. Change the badge text in `ff` from `早送り` to `Fast-forward`.

   It also moves a badge reset that lands on a skipped beat to the next kept beat.
3. Settings that worked: `speed: 4`, `cps: 48`, `maxZoom: 1.4`, `pollRunMax: 1.6`, `chapterHold: 3.0`, `introHold: 2.4`, `capArrows: False`, `hudBar: True`, `capBar: True`, `partLabel: 'Part {n}'`.
4. Captions:
   - One line of about 10–14 words, describing only what is on screen.
   - Reading time is set automatically (about 0.3 s per English word, minimum 2.6 s).
   - Use real numbers from the screen (e.g. "All 39 tests passed", "15 open findings").
   - No marketing words ("revolutionary", "seamless", "magic").
   - Hold key results for 2.5–3.6 s.
5. Shorten Devin's wait time to about 1.5–2.5 s, and keep idle time under 3 s.
6. For edit-only fixes, change `make_spec.py` and rebuild. Don't re-record.

## 5. Check before the full build

Run from `videos/`:
```sh
node _kit/tools/render.mjs <folder> --count       # total frames (60 fps)
node _kit/tools/render.mjs <folder> --timeline    # part start/end, section and badge times
node _kit/tools/render.mjs <folder> --frames 2000,9000,33000 --out /tmp/chk --workers 2
```
- In every part, check stills of the header, the caption row, the part cards, the input boxes and the badge.
- Check that no caption runs into the badge and that the header part list doesn't collide with a long section title.
- **Transition glitches we hit:**
  - The Devin UI flashed for about 1 s between the title card and part 1's card.
  - After later part cards, the previous part's last screen flashed before the new one.

  To check, use `--timeline` and render a frame every few frames across each card's start and end. Each card must go straight to its own part's first screen.

## 6. Build and export

```sh
SEG=1000 WORKERS=4 bash _kit/tools/build.sh <folder>   # about 2 h for 10 min of 4K on a Mac
```
- `SEG` renders and encodes 1,000 frames at a time, so the disk doesn't fill up.
- If the disk gets nearly full (`TypeError: Failed to fetch`), first make sure no render is running. Then delete the leftover Puppeteer profiles (about 360 MB each):
  `rm -rf "$(getconf DARWIN_USER_TEMP_DIR)"puppeteer_dev_chrome_profile-*`.
- The 4K output is about 170 MB, and GitHub's per-file limit is 100 MB. Re-encode it in two passes:
  ```sh
  for p in 1 2; do o=/dev/null; [ $p = 2 ] && o=/tmp/4k.mp4
    ffmpeg -v error -y -i <folder>.mp4 -c:v libx264 -preset slow -b:v 1250k -pass $p -passlogfile /tmp/p4k \
      -tune animation -g 120 -pix_fmt yuv420p -color_primaries bt709 -color_trc bt709 -colorspace bt709 -an -movflags +faststart -f mp4 $o
  done && mv /tmp/4k.mp4 <folder>.mp4
  ```
  That gives about 90 MB for 9:44; the 1080p file is about 43 MB.
- Verify each output:
  ```sh
  ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate -show_entries format=duration -of compact <file>
  ```
  Expect one `video` stream and no `audio` stream, 3840×2160 or 1920×1080, `60/1`, and the expected duration.

## 7. Deliver

- Open one PR on the user's video repo containing:
  - `capture.mjs`, `shots_p*/`, `merge.py`, `make_spec.py` and `spec.js`
  - `DESIGN.md` and `README.md`
  - both MP4s and `poster.png`
- Push large MP4s in their own commit.
- `README.md` gets the part table with the real results and PR links, plus the retake phases for each part.
- Send the 1080p file in chat with its length. List any leftover demo resources. Don't merge without approval.
