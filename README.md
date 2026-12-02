# davidmikhael.github.io

Personal research website of David Mikhael: deep brain stimulation, functional connectomics and neural biomarkers.

## Deploy on GitHub Pages (about 5 minutes)

1. Sign in to GitHub and create a **new public repository** named exactly `<your-username>.github.io`
   (for example `davidmikhael.github.io`). That name makes the site live at `https://<your-username>.github.io`.
2. Upload `index.html`, `headshot.jpg` and `David_Mikhael_CV.pdf` (Add file → Upload files → Commit).
3. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Wait a minute, then open `https://<your-username>.github.io`.

Command-line alternative:

```bash
git clone https://github.com/<your-username>/<your-username>.github.io.git
cd <your-username>.github.io
cp /path/to/index.html /path/to/headshot.jpg /path/to/David_Mikhael_CV.pdf .
git add . && git commit -m "Launch personal site" && git push
```

## Editing

Everything lives in `index.html` (no build step). Common edits:

- **CV**: replace `David_Mikhael_CV.pdf` with a newer file of the same name. The "Download CV" button hides itself if the PDF is missing.
- **Photo**: replace `headshot.jpg` (square, about 480×480 px).
- **CAP analysis repo**: once `DBS_fMRI_CAPanalysis` is public, wrap its title in a link and replace the
  "Public release with the OCD manuscript." line.
- **Custom domain** (optional): add a `CNAME` file containing e.g. `davidmikhael.com` and configure DNS per GitHub's Pages docs.
