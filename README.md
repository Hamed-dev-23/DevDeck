# 🧰 DevDeck — Developer Workspace

A command-palette-first workspace for your everyday developer tools. No build step, no dependencies: open `index.html` and go.

## Highlights

- **Command palette** — press `Ctrl/⌘ + K` to search repos, notes, commands and pages, then press Enter to run
- **Git repositories** — import your public repos from GitHub, copy clone commands
- **Terminal shortcuts** — your own one-liners, one click to copy
- **API tester** — all methods, request history, response timing, copy as cURL
- **Database connections** — connection strings for PostgreSQL, MySQL, MongoDB, Redis (passwords are never stored)
- **Project notes** — autosave and word count
- **Toolbox** — format/minify JSON, Base64, URL encode/decode, JWT decode, UUID, epoch converter
- **Quick commands** — searchable cheat sheet for Git, Docker, Node, Linux, Python, SQL
- **Backup** — export and import all your data as JSON
- Data stays in your browser (`localStorage`)

## Run locally

```bash
git clone https://github.com/<your-username>/devdeck.git
cd devdeck
python -m http.server 8000
```

## Deploy on GitHub Pages

1. Push the repo to GitHub.
2. Open **Settings → Pages**.
3. Choose branch `main` and folder `/ (root)`, then **Save**.
4. Your site goes live at `https://<your-username>.github.io/devdeck/`.

## Roadmap

- [ ] Saved API request collections
- [ ] Markdown preview for notes
- [ ] GitHub issues and pull requests panel
- [ ] Custom command categories
- [ ] Light theme

## License

MIT
