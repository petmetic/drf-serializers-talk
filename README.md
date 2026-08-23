# DRF Serializers — the talk

A ~20 min talk for Python devs (jr–senior) on Django REST Framework serializers:
validation, nesting, and when to override which method.

## Files

- **`slides.md`** — the talk, as [Marp](https://marp.app) markdown. Renders as
  slides; diffs like normal text in PRs. Speaker notes are HTML comments
  (`<!-- ... -->`) under each slide — visible in Marp's presenter view, not on
  the slide itself.
- **`diagrams/`** — the five PNG diagrams the slides embed (write pipeline,
  override decision map, nested read/write flows, etc).
- **`drawio/serializers-talk.drawio`** — the same five diagrams, editable in
  [draw.io](https://app.diagrams.net) / the VS Code Draw.io extension. Edit
  here, re-export PNGs into `diagrams/` if you change them. This is the
  source of truth for the talk's diagrams.
- **`drawio/drf-serializer-flows.drawio`** — a separate, more detailed
  6-page reference diagram (full validation/read/write/nested flows with
  method-level grouping boxes). Not used by the slides — useful as deeper
  backup material or a standalone reference doc.

## Viewing / presenting

**VS Code:** install the [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
extension, open `slides.md`, click the preview icon.

**CLI** (no install needed, via `npx`):

```bash
# HTML you can open in any browser
npx @marp-team/marp-cli slides.md -o slides.html --allow-local-files

# PDF (needs a local Chrome/Chromium/Edge/Firefox install)
npx @marp-team/marp-cli slides.md -o slides.pdf --allow-local-files

# PowerPoint
npx @marp-team/marp-cli slides.md -o slides.pptx --allow-local-files
```

`--allow-local-files` is required because the deck references local images
in `diagrams/`.

## Editing

- Slide breaks are `---` on their own line.
- `<!-- _class: lead dark -->` before a slide gives it the dark title-slide
  treatment; omit it for the default light content slides.
- Speaker notes: any `<!-- ... -->` comment block is treated as notes, not
  shown on the rendered slide.
- Keep bullet lists to ~5 items and code blocks to ~10 lines per slide — the
  theme's font sizes were tuned to fit that; going much bigger will overflow
  the slide (there's no auto-shrink in Marp).

## Publishing to GitHub Pages

This repo includes `.github/workflows/pages.yml`, which builds `slides.md` to
HTML with Marp and deploys it to GitHub Pages on every push to `main`. No
token handling needed — GitHub Actions provisions its own deploy credentials
for this.

**One-time setup** (in the repo's web UI, after the first push):
Settings → Pages → **Source: GitHub Actions**. That's it — no branch to
create, no secrets to add.

**To push this repo for the first time**, from inside this folder:

```bash
git init
git add .
git commit -m "DRF serializers talk"
gh repo create <your-repo-name> --public --source=. --push
```

(`gh repo create ... --push` creates the GitHub repo and pushes in one step.
If the repo already exists: `git remote add origin <url> && git push -u origin main`.)

After the first push, open the repo's **Actions** tab to watch the build, then
**Settings → Pages** to grab the published URL
(`https://<you>.github.io/<repo-name>/`). Every later push to `slides.md` or
`diagrams/` re-triggers the build automatically.

