# Docs

A standalone, local-first document editor with a familiar Docs-style layout. New documents start blank as “Untitled document.” It is built with plain HTML, CSS, and JavaScript, so it runs as a static site with no build step, server, or dependencies.

> Docs is an independent project. It is not affiliated with or endorsed by Google.

## Features

- Rich-text editing with headings, lists, checklists, alignment, indentation, links, tables, images, and page breaks
- Font family, font size, text color, highlight color, line spacing, and paragraph spacing
- Document tabs with add, rename, duplicate, delete, and per-tab content and comments
- Document outline generated from the active tab's headings
- Find and replace with match highlighting
- Comments anchored to selected text
- Autosave to browser local storage, plus version history (up to 12 recent versions)
- Multiple local documents with search, open, copy, rename, move, and delete
- Page setup for Letter, A4, Legal, and Tabloid, portrait or landscape, margins, and page color
- Zoom controls, print layout toggle, ruler with draggable margins, and full screen
- Share links that encode a document into the URL, and downloads as HTML, plain text, or Word-compatible `.doc`
- Import `.html` and `.txt` files, paste or drop images, and print documents

## Run locally

Because the site is fully static, you can open `index.html` directly. For the best results (and to match GitHub Pages), serve the folder over HTTP:

```powershell
# Any static server works. For example, with Python:
python -m http.server 8080
```

Then visit <http://localhost:8080>.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `paper-docs`).
2. Upload the **contents of this folder** to the repository root. The repository root should contain `index.html`, `styles.css`, `app.js`, `favicon.svg`, `assets/`, and this README.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. GitHub will publish the site at `https://<your-username>.github.io/<repository>/` after a short delay.

The included `.nojekyll` file tells GitHub Pages to serve the files as-is. All asset paths are relative, so the site works from a repository subpath.

## Data and privacy

- Documents are stored in this browser with `localStorage`. Nothing is uploaded anywhere.
- Clearing browser data, using private browsing, or switching browsers will remove access to local documents.
- Share links contain the complete document in the URL fragment. Anyone with the link can open a copy, so do not share links to private content.
- Download a copy of important documents before clearing browser storage.

## Structure

```
paper-docs/
├─ index.html      App shell, menus, toolbar, and dialogs
├─ styles.css      Layout, editor, print, and responsive styles
├─ app.js          Editor logic, storage, comments, versions, and export
├─ favicon.svg     App icon
├─ assets/         Vendored Material Symbols and Roboto fonts with licenses
└─ .nojekyll       GitHub Pages support
```

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Save now | `Ctrl+S` |
| Open document | `Ctrl+O` |
| New document | `Ctrl+Alt+N` |
| Print | `Ctrl+P` |
| Find and replace | `Ctrl+H` |
| Word count | `Ctrl+Shift+C` |
| Bold / italic / underline | `Ctrl+B` / `Ctrl+I` / `Ctrl+U` |
| Insert link | `Ctrl+K` |
| Add comment | `Ctrl+Alt+M` |
| Select all | `Ctrl+A` |
| Insert page break | `Ctrl+Enter` |
| Keyboard shortcuts | `Ctrl+/` |

## Font licenses

The Material Symbols Outlined font is licensed under the Apache License 2.0. See `assets/MATERIAL-SYMBOLS-LICENSE.txt`.

The Roboto font is licensed under the Apache License 2.0. See `assets/ROBOTO-LICENSE.txt`.
