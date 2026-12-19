# AI-Native Manufacturing (free online edition)

*Physics, Measurement and Decisions in the Semiconductor Fab* by Hiroshi (Hao) Hu.

Built with [Quarto](https://quarto.org). Every push to `main` rebuilds the book and publishes it to GitHub Pages.

## Put the book online (about 30 minutes, once)

1. **Create the repository.** On GitHub, click **New repository**, name it `ai-native-manufacturing`, choose **Public**, and create it without a README.
2. **Upload the files.** On the new repository page, click **uploading an existing file**, drag in everything from this folder (including the hidden `.github` folder; if your computer hides it, upload `publish.yml` into a folder you create named `.github/workflows`), and click **Commit changes**.
3. **Check the user name.** `_quarto.yml` is already set to `HHU-gh`.
4. **Allow the workflow to publish.** Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save.
5. **Wait for the first build.** The **Actions** tab shows "Publish book" running; it takes a few minutes.
6. **Turn on Pages.** Settings → Pages → Source: **Deploy from a branch** → Branch: **gh-pages**, folder **/ (root)** → Save.
7. The book is live at `https://hhu-gh.github.io/ai-native-manufacturing/`.

## Adding or editing a chapter

- Chapters are in `chapters/` as `.qmd` files (Markdown with optional Python code cells).
- Edit a file on GitHub (pencil icon) and commit; the book rebuilds automatically.
- To add a chapter, replace a "Coming soon" file with your text, following the chapter template in the appendix.

## Rules for content

- All worked-example data are fictional and marked as such.
- No company, customer or internal data.
- Each chapter ends with *For the classroom* exercises.
- Every source is cited in the text in IEEE style. Add new sources to `references.bib` and cite them as `[@key]`.

## Build locally (optional)

```
pip install jupyter numpy matplotlib pandas
quarto preview
```
