# DRF Serializers — the talk

A ~20 min talk for Python devs (jr–senior) on Django REST Framework serializers:
validation, nesting, and when to override which method.

## Files

- **`Stop Overriding Everything (standalone).html`** — the talk deck. A
  self-contained export (fonts, scripts, and diagrams all embedded) — open it
  directly in a browser, no build step, no server needed. This is the
  audience-facing view: **it never displays speaker notes.**
- **`speaker-notes.html`** — a separate presenter console: current slide's
  notes (large), a preview of the next slide, a slide list for jumping
  around, and an elapsed-time clock. Open it on your own laptop screen while
  the deck above is projected/shared — see "Presenting" below.

## Presenting

1. Open **`Stop Overriding Everything (standalone).html`** — this is what
   the audience sees. Put it on the projector / share this window. Advance
   slides with →/Space (back with ←).
2. Open **`speaker-notes.html`** in a second window on your own screen —
   this is only for you.
3. When both are open in the same browser from the **same origin** (e.g.
   both loaded from the published GitHub Pages URLs, not two local
   double-clicked files), the notes window auto-follows the deck as you
   press →/← in it — no separate clicking needed. The badge in the notes
   window's header shows "synced to deck" once this kicks in.
4. If you ever open the notes page first, or the two drift out of step,
   click any slide title in the notes window's right-hand list to jump
   straight to it — the deck itself is untouched by this, so there's no
   risk of a stray click there disrupting what the audience sees.

Cross-window sync uses `BroadcastChannel`, which requires both pages to
share an origin. Two files opened straight from disk (`file://`) may not
reliably sync depending on the browser — running through GitHub Pages (or
any local static server) is the reliable path. Either way, the notes window
also works perfectly well as a manual, click-through set of note cards if
sync doesn't connect.

## Editing

The deck is a design-canvas export, not source markup meant for hand
editing — make changes in the original canvas/design tool and re-export
over this file. If you do, re-run the extraction below to regenerate
`speaker-notes.html` from the new file's embedded `data-speaker-notes`
attributes (order is driven by each slide's `data-screen-label`, not its
position in the file — the canvas doesn't guarantee those match).

## Publishing to GitHub Pages

`.github/workflows/pages.yml` copies the deck and the notes page into
`dist/` and deploys them to GitHub Pages on every push to `main` that
touches either file. No build step, no token handling — GitHub Actions
provisions its own deploy credentials.

**One-time setup** (in the repo's web UI, after the first push):
Settings → Pages → **Source: GitHub Actions**.

After a push, open the repo's **Actions** tab to watch the deploy, then hit
`https://<you>.github.io/<repo-name>/` for the deck and
`https://<you>.github.io/<repo-name>/speaker-notes.html` for the notes
console.
