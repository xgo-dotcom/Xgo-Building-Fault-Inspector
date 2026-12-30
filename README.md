# Xgo Building Fault Inspector v1000.0

Manual photo inspection and engineer report tool for construction — idea 5 from the 12 Claude Code use cases Joel picked (AI-driven engineering), built as an honest manual tool.

## What it does

- Upload a photo of a wall or slab (local only, in-browser, nothing sent anywhere), or use the built-in demo wall photo.
- Tap the photo to place a fault marker, then record:
  - Fault type: Crack, Honeycombing, Leak / water ingress, Efflorescence, Delamination, Corrosion
  - Severity: Low, Medium, High, Critical
  - Size / length, location, and notes
- Markers are numbered on the photo, colour-coded by severity, listed, filterable by type or Critical-only, and deletable.
- Summary counts (total, High, Critical, fault types) and recommended next steps generated from the severities you entered.
- Generate a printable inspection report (Print / save as PDF), export the inspection as JSON, or copy a short summary.

## Honest limits — read this first

- **No AI detection.** This app does not detect faults automatically. There is no image analysis, no model, and no automatic diagnosis. Every fault is marked by a human inspector.
- **Not structural advice.** A qualified engineer must verify every finding before any repair, safety or cost decision.
- Photos stay on the device. No account, no network calls, no external resources.
- Next steps are general inspection prompts only, not a repair specification.

## How to use (phone)

1. Fill in the inspection details (project, client, inspector, date, element, location).
2. Upload a photo, or tap "Use demo wall photo".
3. Tap the photo where the fault is, choose the fault type and severity, add size / location / notes, tap "Add marker". Repeat for each fault.
4. Check the summary and next steps.
5. Tap "Generate report", then "Print / save as PDF" or "Export JSON".

## Files

- `index.html` — single-file app, no build step, no external resources
- `test.js` — jsdom regression tests (`node test.js`)
- `README.md` — this file

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Tests

Run `node test.js` — jsdom tests, 0 JS errors expected.

## Price

Suggested: A$20/month. Single-purpose app, separate from all other Xgo apps.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.

## New specifications upgrade — v1000.0 (28 Dec 2026)

Upgraded locally to the Xgo new specifications: version label **v1000.0** shown in the app, a left-hand scrolling icon rail (every button scrolls to the top, a section, or the help/limits section), phone-first responsive layout with no horizontal overflow at 390px, dark terminal professional design, and honest demo/starter limits stated in-app and here. This package stays separate and single-purpose.

### How to use

Open `index.html` in a browser (phone or desktop) — no build step.

1. Fill in the inspection details (project, client, inspector, date, element, location).
2. Upload a photo of the wall/slab, or use the built-in demo wall photo.
3. Tap the photo where each fault is, choose type/severity, add size/location/notes, and add the marker.
4. Check the summary and next steps, then generate the report to print/save as PDF or export JSON.

### Honest limits

Manual inspection only — no AI detection, no image analysis and no automatic diagnosis. Every fault is marked by a human, and a qualified engineer must verify findings before any repair, safety or cost decision. Not structural advice.

### Local & privacy

Local only: photos stay on this device, in this browser. Nothing is uploaded, sent or stored online; no account and no network calls.

### Guide & promo

Step-by-step guide picture: `guide.png`. Promo video: `promo.mp4`. Both are referenced for the GitHub package where they exist; they are not added by this local upgrade.

### Tests

Run `node test.js` (Node with jsdom available). All checks must pass with 0 JS errors before this package is called upgraded.

### Permission rules & licence

Ask first / open an issue before coding. Pull requests only, at least one approval, and moelzy merges. Publishing to GitHub/Stripe/PayPal needs moelzy's approval, in batches, with live links sent per section — do not push, delete, merge, or change visibility/licences without that approval.

© Joel Garland / Xgo — All Rights Reserved. Do not copy, redistribute or use commercially without permission.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Building Fault Inspector uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Manual photo inspection and engineer report tool for construction — idea 5 from the 12 Claude Code use….
