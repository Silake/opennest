# OpenNest — Landing Page

Open source community landing page for product people. Deployable on GitHub Pages with zero build steps.

## 🚀 Deploy to GitHub Pages

### Option A — Automatic (recommended)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under *Source*, select **Deploy from a branch**
4. Choose **`main`** branch, **`/ (root)`** folder
5. Click **Save**

Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute.

### Option B — GitHub Actions (for CI/CD)

A workflow file is included at `.github/workflows/deploy.yml`. It will automatically deploy on every push to `main`.

## 📁 Structure

```
opennest-github-pages/
├── index.html          # The full landing page (self-contained)
├── README.md           # This file
└── .github/
    └── workflows/
        └── deploy.yml  # Optional GitHub Actions workflow
```

## ✏️ Customisation

All styles live in the `<style>` block inside `index.html`. Key CSS variables are at the top of the style block:

```css
:root {
  --bg:      #0c0d0f;   /* page background */
  --accent:  #c8f06e;   /* lime green — primary accent */
  --accent2: #e8a020;   /* amber — secondary accent */
  --teal:    #2ec4b0;   /* teal — badge / highlight */
}
```

## 📄 License

Free to use, share & fork — open source forever.
