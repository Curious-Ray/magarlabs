# Vibes Batch Studio

> Vibes Batch Studio is an independent Chrome side-panel extension by Deepak Thapa that batch-runs your own prompts in your own signed-in Vibes.ai project, one at a time, and downloads the results.

## What it does

Vibes Batch Studio takes over the repetitive loop of typing a prompt into Vibes.ai, pressing Generate, waiting, and saving the result. You open a Vibes project (vibes.ai/projects/<id>, Generate tab), paste one prompt per line into the side panel, choose a mode, and press Start. The extension runs each prompt in turn with a random pause between them, downloads each result, and keeps a local library and activity log. No API key and no scripts are required. It uses your own Vibes account and your own credits.

## Key features

- Modes: Text → Video, Text → Image, Lip sync.
- Character, Style and Scene ingredients from your Vibes media; video start and end frames; lip sync with a start frame plus a voice or music track.
- Project image uploader (PNG, JPEG, WebP).
- Video resolution: current Vibes setting, 480p or 720p.
- One prompt per line; append or replace from a text file; Clear with Undo; Jump to prompt.
- Prompts run one at a time with a random pause (8–15 s by default, adjustable 0–120 s) and a "Next prompt in Ns" countdown.
- Run only part of the list ("Run prompts N to M").
- Optional aspect ratio (16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3), sent as a request at the start of each prompt. Vibes has no aspect setting, so this is a request, not a guarantee.
- Chain videos: each video starts from the previous video's last frame; if a link fails the batch stops.
- Credit safety: a prompt counts as spent the moment Generate is clicked, so resuming never pays twice; a prompt Vibes never started is retried once; leftover Vibes dialogs are closed before each prompt; staged media is never discarded.
- Dry run (Simulation mode): fills the composer and checks Generate without generating, downloading or uploading.
- Auto-downloads with prompt-based filenames; CSV report export.
- Tabs: Create, Queue, Library, Activity, Settings.

## Privacy

Prompts, settings, the library and the activity log stay in local extension storage on your device. The activity log never records prompt text. Sign-in (email and password with email verification, or Google) is handled by Google Firebase Authentication. No analytics or tracking. The extension downloads a small data-only selector/config file from vibes-batch-studio.pages.dev (Cloudflare) to keep up with Vibes page changes. Support reports are only sent if you copy and send them yourself.

## Affiliation

Vibes Batch Studio is independent. It is not affiliated with, endorsed by, or sponsored by Meta or Vibes.ai. It does not provide Vibes credits and does not bypass Vibes limits or policies.

## Links

- Product page: https://curiousmgr.me/vibes-batch-studio/
- Guide: https://curiousmgr.me/vibes-batch-studio/guide
- Privacy: https://curiousmgr.me/vibes-batch-studio/privacy
- Terms: https://curiousmgr.me/vibes-batch-studio/terms
- Contact: https://curiousmgr.me/vibes-batch-studio/contact
- Support: X @curious_mgr (https://x.com/curious_mgr), email thapadeepak726@gmail.com

Availability: Google Chrome only. Coming soon to the Chrome Web Store (not yet listed). Current version 0.1.0.

Last updated: 2026-12-09.
