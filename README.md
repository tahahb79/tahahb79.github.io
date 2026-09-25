# Ali Habibi — Personal Portfolio Website

A lightweight, configuration-driven personal portfolio built with HTML, vanilla JavaScript, Tailwind CSS, and GitHub Pages. Live at [tahahb79.github.io](https://tahahb79.github.io/).

All content (text, links, projects, publications) lives in JSON files under `config/`. The HTML pages are static shells that a small JavaScript loader fills in at page load. If you want to reuse this site for yourself, this README explains exactly what to change and what to avoid.

## Features

- Responsive home page with profile image and navigation buttons
- Resume, CV, Projects, and Publications pages
- Dark mode with saved theme preference
- GitHub, LinkedIn, Google Scholar, and email links
- Relative paths, so it works as a user site or a project site

## Pages and their configuration

The loader picks the config file that matches the page name (`resume.html` → `config/resume.config.json`).

| Page | Config file | Purpose |
| --- | --- | --- |
| `index.html` | `config/index.config.json` | Home: photo, greeting, short bio, navigation buttons |
| `resume.html` | `config/resume.config.json` | Short resume: summary, skills, experience, education |
| `cv.html` | `config/cv.config.json` | Longer academic CV: publications, projects, references, languages |
| `projects.html` | `config/projects.config.json` | Project cards with images and links |
| `publications.html` | `config/publications.config.json` | Academic publications and technical articles |

## How to make it yours

Follow these steps in order.

1. **Fork or copy the repository** and clone it.
2. **Edit every file in `config/`.** Replace all personal data (name, links, email, text). Use the field reference below.
3. **Replace the images.**
   - Put your profile photo in `images/` and update `page.favicon` and `main.profile.image` in the configs. The current file is `images/Ali Habibi.png`. Spaces in file names must be written as `%20` in JSON, so a simpler name such as `profile.jpg` avoids problems.
   - Replace or delete the `images/project-*.svg` files and point each project's `image` paths at your own pictures.
4. **Update the footer date** (`footer.lastUpdated`) in every config whenever you change content.
5. **Update the metadata** in `package.json` (`name`) and the copyright line in `index.html`.
6. **Test locally** (see [Run Locally](#run-locally)), then publish (see [Deployment](#deployment)).

### Tips for the best result

- **Optimize your photo.** Use a square JPG or WebP around 800×800 px and under 200 KB. A multi-megabyte PNG is the slowest thing on the home page.
- **Keep bullet points short and specific.** Lead with what you built and end with a measurable result (for example "97.6% accuracy on LFW").
- **Keep Resume and CV consistent.** They share facts such as degrees, dates, GPA, and job titles. Change both when one changes.
- **Use full HTTPS links** for GitHub, Google Scholar, DOIs, and demos.
- **Use `%20` for spaces** in image paths inside JSON.
- **Do not start paths with `/`.** Relative paths (`images/photo.jpg`) keep the site working on project sites such as `username.github.io/repo/`.

## Config field reference

Every file needs valid JSON. **The loader does not check for missing keys.** If a key listed below is missing, that page can render blank, so keep the whole structure and use an empty list (`[]`) or empty string (`""`) for sections you do not need.

### Shared by all pages

```json
{
  "page":   { "title": "Tab title", "favicon": "images/profile.png" },
  "header": { "name": "Your Name", "subtitle": "Optional, home page only" },
  "navigation": { "links": [ { "text": "Resume", "url": "resume.html", "active": false } ] },
  "socialLinks": { "github": "", "linkedin": "", "email": "", "googleScholar": "" },
  "footer": { "lastUpdated": "September 2026" }
}
```

- Set `"active": true` on the link that matches the current page.
- Leave a `socialLinks` value out or empty to hide that icon.

### `index.config.json`

`main.profile` (`image`, `fallbackImage`, `altText`), `main.greeting`, `main.subheading`, `main.description`, and `main.circles`, which is a list of buttons: `label`, `link`, `class` (Tailwind color classes), and optional `"external": true` to open in a new tab.

### `resume.config.json`

- `main.title`, `main.downloadSection` (`title`, `description`, `button.text`, `button.link` — usually a link to your PDF)
- `main.professionalSummary`: `title`, `paragraphs` (list of strings)
- `main.skills`: `title`, `categories` (list of `{ "title", "items": [strings] }`)
- `main.experience`: `title`, `jobs` (list of `{ title, company, location, period, responsibilities: [strings] }`; `location` may be `""`)
- `main.education`: `title`, `degrees` (list of `{ degree, school, location, period, details: [strings] }`)

### `cv.config.json`

`main` contains these sections, each with a `title`: `downloadSection`, `professionalSummary` (`paragraphs`), `education` (`degrees`), `publications` (`items`: strings), `academicProjects` (`items`: `{ title, description }`), `experience` (`jobs`), `technicalSkills` (`items`: strings), `languages` (`items`: strings), `references` (`items`: `{ name, role, position }`).

### `projects.config.json`

`main.title`, `main.subtitle`, and `main.projects`, a list of:

```json
{
  "id": "unique-id",
  "title": "Project name",
  "description": "What it does and the result.",
  "technologies": ["Python", "PyTorch"],
  "image": { "src": "images/p.svg", "fallback": "images/p.svg", "alt": "Description" },
  "links": { "github": "https://...", "demo": "https://..." }
}
```

Both `links.github` and `links.demo` are optional. They appear as "View Code" and "Live Demo".

### `publications.config.json`

`main.title`, `main.subtitle`, and `main.sections`:

- `academic.publications`: list of `{ title, venue, description, links: { paper, cite } }`
- `technical.articles`: list of `{ title, publisher, description, link }` (can be `[]`)

## Run Locally

The site loads its config with `fetch`, so it must be served over HTTP. Opening the HTML with `file://` will not work.

```bash
npm ci
npm run build          # generate css/output.css
python3 -m http.server 8000
```

Open `http://localhost:8000`. Use `npm run watch` while editing styles.

`css/output.css` is generated by Tailwind and is committed, so the site works on GitHub Pages without a build step. Run `npm run build` and commit the result **only if** you change HTML, `css/main.css`, `css/style.css`, `tailwind.config.js`, or use a Tailwind class that is not already used in the site.

## Deployment

Choose one of the two options.

**Option A — Deploy from a branch (simplest).** In **Settings → Pages**, set **Source** to **Deploy from a branch** and pick your branch (for example `master`, or `gh-pages`) with folder `/ (root)`. Commit the built `css/output.css`. This is how the live site runs today, using the `gh-pages` branch.

**Option B — GitHub Actions.** In **Settings → Pages**, set **Source** to **GitHub Actions**. The workflow in `.github/workflows/nodejs.yml` builds the CSS and deploys on every push to the **`main`** branch, so your default branch must be named `main` (or edit the `branches:` line in the workflow).

Repository names decide the URL:

- User site: a repository named `username.github.io` is served at `https://username.github.io/`
- Project site: any other name is served at `https://username.github.io/repository-name/`

After you push, GitHub Pages usually needs 1–2 minutes to update. Use a hard refresh (Ctrl+Shift+R) to see changes.

## Project Structure

```text
.
├── config/                 # all editable content (JSON)
├── css/
│   ├── main.css            # Tailwind entry
│   ├── style.css           # theme colors and custom styles
│   └── output.css          # generated by npm run build
├── images/                 # profile photo and project images
├── js/
│   ├── config-loader.js    # reads config and renders each page
│   ├── init.js             # startup
│   └── theme-manager.js    # dark/light mode
├── .github/workflows/nodejs.yml
├── index.html  resume.html  cv.html  projects.html  publications.html
├── package.json
└── tailwind.config.js
```

## Limitations

- The page layout is fixed. You can change content, but adding a new section (for example "Awards") requires editing the HTML page and `js/config-loader.js`.
- Content is rendered by JavaScript after the page loads, so search engines and link previews see less than a visitor does. For better search results, add a static `<title>`, `<meta name="description">`, and Open Graph tags to each HTML file.
- Config values are inserted as HTML, so only put text you trust in the config files.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
