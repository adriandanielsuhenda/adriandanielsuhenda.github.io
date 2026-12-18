# Adrian Suhenda – portfolio

Live site: https://adriandanielsuhenda.github.io

## Adding or editing a project

Each project is one folder in `_projects/`:

```
_projects/
  tail-boom-mounts/
    index.md        <- text, tags, order
    1-tail-mounts.jpg
    2-tail-fuselage.jpg
    3-tail-fea.jpg
```

- Every image or video (`.jpg .png .webp .gif .mp4 .webm`) in the folder appears automatically in the project gallery, in filename order.
- The card on the home page uses `cover.jpg` if there is one, otherwise the first file alphabetically. Prefix files with `1-`, `2-`, `3-` to control order.
- `index.md` front matter: `title`, `summary`, `context`, `date_range`, `tags`, `featured` (true = shown on home), `order` (home page position), and `published: false` to hide a project.
- The body of `index.md` is plain Markdown (the PDF layout uses Problem / Solution / Results).

## Site-wide

- Headshot: add `images/headshot.jpg` and it appears in the hero.
- Resume: add `resume.pdf` at the root and a Resume link appears in the header.
- Name, email and LinkedIn live in `_config.yml`.

## Workflow

Ask Claude for the change (swap, crop, reorder photos, edit text, add a project). Claude edits a local copy and shows a preview. Nothing goes live until you say "push".
