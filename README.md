# Ava-Rose Beech: research website

A free, fast, single-page academic site hosted on **GitHub Pages**. There are no ads, no monthly fee, and Google indexes it.

---

## Part 1: Put the site online (about 15 minutes, free)

1. **Create a free GitHub account** at github.com.
   Choose the username **`avarosebeech`** if it's available. Your username becomes your web address: `https://avarosebeech.github.io`. Having your name in the address helps Google match it to searches for your name.
   *If you pick a different username, see "Changing the address" at the bottom.*

2. **Create the repository.** Click the **+** (top right) → **New repository**.
   - Repository name: **`avarosebeech.github.io`** (it must match your username exactly)
   - Set it to **Public**
   - Click **Create repository**

3. **Upload the files.** On the new repository page, click **"uploading an existing file"** (or **Add file → Upload files**).
   Unzip `avarosebeech-website.zip` on your computer, open the folder, and drag **everything inside it** into the upload box: the four pages (`index.html`, `research.html`, `teaching-outreach.html`, `cv.html`), `style.css`, `404.html`, `robots.txt`, `sitemap.xml`, `README.md`, and the `images` and `files` folders.
   Scroll down and click **Commit changes**.

4. **Turn on Pages.** Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
   After 1–2 minutes your site is live at **https://avarosebeech.github.io**.

---

## Part 2: Get it to show up when people Google your name

Google usually needs a few days to a few weeks to index a brand-new site. These steps speed that up and help you rank first for "Ava-Rose Beech".

1. **Tell Google the site exists (most important).**
   - Go to **search.google.com/search-console** and sign in with any Google account.
   - Click **Add property**, choose **URL prefix**, and enter `https://avarosebeech.github.io/`.
   - Verification: choose **HTML file**. Download the small file Google gives you, upload it to your repository (Add file → Upload files → Commit), then click **Verify**.
   - In the left menu, open **Sitemaps**, enter `sitemap.xml`, and click **Submit**.
   - Open **URL Inspection**, paste your site address, and click **Request indexing**.

2. **Link to it from everywhere you already show up.** Links from trusted sites are the strongest signal Google uses.
   - **LinkedIn:** Edit intro → Website → add the link.
   - **ORCID:** add it under "Websites & social links".
   - **Google Scholar:** create a profile (free) and add the homepage link.
   - **UC Rangelands Lab / Graduate Group in Ecology people pages:** ask to have your link added.
   - **Email signature, CV header, and conference slides.**

3. **Retire the old Google Site.** Once the new site appears in search, replace the old site's content with one line ("My website has moved: avarosebeech.github.io") or unpublish it, so the two don't compete.

---

## Part 3: Editing the site yourself

Each page is its own file:

| Page | File |
|---|---|
| Home | `index.html` |
| Research | `research.html` |
| Teaching and outreach | `teaching-outreach.html` |
| CV | `cv.html` |
| Colors and fonts (all pages) | `style.css` |

**To change text:** open the file on GitHub, click the **pencil icon**, and look for the green `<!-- EDIT: ... -->` notes. They sit right above each piece of text you're likely to change. Type over the words between the tags (like `<p>` and `</p>`), then click **Commit changes**. The live site updates in about a minute.

- **New paper, talk, or award:** on `cv.html`, copy one whole `<li>…</li>` line, paste it below, and change the words.
- **Swap a photo:** upload a new photo to the `images` folder with **the same file name** as the one you're replacing (for example `portrait.jpg`). It replaces the old one everywhere.
- **New CV PDF:** upload it into `files/` named `Beech_Ava-Rose_CV.pdf`.
- **Change colors:** the first lines of `style.css` hold the six site colors. Change a code like `#EE8A74` and the whole site updates.
- After big updates, change the `<lastmod>` dates in `sitemap.xml`.

Tip: if you break something, click **History** on the file in GitHub to go back to an earlier version.

## Changing the address

If your GitHub username isn't `avarosebeech`, use find-and-replace to swap `avarosebeech.github.io` for `YOURUSERNAME.github.io` in all four page files, **robots.txt**, and **sitemap.xml**, and name the repository `YOURUSERNAME.github.io`.

**Optional (not free):** a custom domain such as `avarosebeech.com` costs about $10–15/year and can be connected in Settings → Pages → Custom domain. It isn't needed to rank for your name.
