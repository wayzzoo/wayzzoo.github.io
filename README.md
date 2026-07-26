# wayzzoo.dev

Static personal portfolio for **wayzzoo**.

## Run locally

No build step is required.

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy

### GitHub Pages

1. Create a repository, for example `wayzzoo.dev`.
2. Push these files to the `main` branch.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**.
5. Select `main` and `/ (root)`.

### Cloudflare Pages

Create a new Pages project from the repository.

- Framework preset: `None`
- Build command: leave empty
- Output directory: `/`

## Structure

```text
.
├── index.html
├── styles.css
├── script.js
└── assets
    └── avatar.jpg
```
