# Aditya Sahdev — personal website

Static site for GitHub Pages (no build step).

```
index.html                  # the page
style.css                   # styles
images/profile.jpg          # <-- add your photo here
files/Aditya_Sahdev_CV.pdf  # CV linked from the page
.nojekyll                   # tells GitHub Pages to serve files as-is
```

## Publish
1. Create a public repo named `<your-github-username>.github.io`.
2. Upload everything in this folder to the repo root (keep the folder structure).
3. Add your photo as `images/profile.jpg` (lowercase, exactly that name).
4. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
5. The site goes live at `https://<your-github-username>.github.io` within a minute or two.

## Updating
- New paper: copy one `<li>…</li>` block in the Publications list of `index.html`.
- New CV: replace `files/Aditya_Sahdev_CV.pdf` with a file of the same name.
