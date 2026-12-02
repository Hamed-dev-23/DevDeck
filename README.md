# 🧰 DevDeck — Developer Workspace

A modern dashboard that puts your everyday developer tools in one place. No build step, no dependencies — just open `index.html`.

## Features

- **Git Repository Manager** — save repos, copy `git clone` commands, open them on GitHub
- **Terminal Shortcuts** — your own one-liners, one click to copy
- **API Testing** — send GET/POST/PUT/PATCH/DELETE requests, inspect status, timing and JSON body
- **Database Connections** — build connection strings for PostgreSQL, MySQL, MongoDB and Redis (passwords are never stored)
- **Project Notes** — notes that save automatically as you type
- **Quick Commands** — searchable cheat sheet for Git, Docker, Node, Linux, Python and SQL
- Dark and light themes, responsive layout, data kept in your browser (`localStorage`)

## Run locally

```bash
git clone https://github.com/<your-username>/devdeck.git
cd devdeck
# open index.html in your browser, or:
python -m http.server 8000
```

## Deploy on GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/devdeck/`.

## Roadmap

- [ ] Import/export your data as JSON
- [ ] Saved API request collections and history
- [ ] GitHub API integration (live repo status, issues, PRs)
- [ ] Markdown preview for notes
- [ ] Custom command categories

## License

MIT
