# Personal website

Plain HTML and one CSS file. There is no build step: the files here are exactly what gets published.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page: introduction, index and all sections |
| `talks.html` | Full list of talks and posters (linked from Conferences) |
| `cv.pdf` | **Add your CV here** (linked from About) |
| `writing/index.html` | List of blog posts ("Sometimes I write") |
| `writing/first-post.html` | Example post: copy it for each new post |
| `style.css` | All the styling; the colours are at the top |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |

## Editing

- Search for `TODO` and replace it with your details.
- Preview: open `index.html` in a browser. Everything works from disk.

## New blog post

1. Copy `writing/first-post.html` to, for example, `writing/learning-basque.html`.
2. Change the title (in `<title>` and `<h1>`), the date and the text.
3. Add one line at the top of the list in `writing/index.html`.

## Publishing

**GitHub Pages**
1. Create a public repository called `USERNAME.github.io`.
2. Push these files to the `main` branch.
3. In Settings → Pages, choose "Deploy from a branch", `main`, `/ (root)`.
4. The site appears at `https://USERNAME.github.io` after a minute or two.

**Codeberg Pages**
Follow the instructions at https://codeberg.page. The repository has to be public. Codeberg changed its Pages system recently, so follow their current steps.

**Your own domain (later)**
Buy the domain from a registrar, then follow your host's custom-domain guide.
On GitHub that is Settings → Pages → Custom domain, plus DNS records at the registrar.
