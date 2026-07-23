# Himanshu Raj — Portfolio Website

A personal CV and projects portfolio, built for GitHub Pages. No build tools required — pure HTML, CSS, and vanilla JavaScript.

---

## 🚀 Hosting on GitHub Pages (Step-by-Step)

### 1. Create a GitHub repository
1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it: `himanshu-raj.github.io` *(or any name — see note below)*
4. Set it to **Public**
5. Click **Create repository**

### 2. Upload the files
**Option A — GitHub Web (easiest):**
1. Open your new repository
2. Click **Add file → Upload files**
3. Drag and drop the entire `himanshu-portfolio` folder contents (all files and folders)
4. Click **Commit changes**

**Option B — Git command line:**
```bash
git clone https://github.com/YOUR-USERNAME/himanshu-raj.github.io.git
# Copy all files into the cloned folder
git add .
git commit -m "Initial portfolio launch"
git push
```

### 3. Enable GitHub Pages
1. In your repository, go to **Settings → Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / Folder: `/ (root)`
4. Click **Save**

### 4. Your site is live!
- If repo is named `himanshu-raj.github.io` → site is at `https://himanshu-raj.github.io`
- Any other repo name → site is at `https://himanshu-raj.github.io/repo-name`

*(May take 1–2 minutes to go live after first deploy)*

---

## 📁 File Structure

```
himanshu-portfolio/
├── index.html              ← Main CV page
├── css/
│   └── style.css           ← All shared styles
├── js/
│   └── main.js             ← Interactions (nav, scroll, expand)
└── projects/
    ├── index.html          ← Projects listing page
    ├── projects.css        ← Projects page styles
    ├── project-page.css    ← Individual project page styles
    └── project-template.html  ← Copy this for each new project
```

---

## ➕ Adding a New Project

1. **Copy** `projects/project-template.html` → e.g. `projects/ims-implementation.html`
2. **Edit** all `🔧 EDIT:` comments in the file with your real content
3. **Add a card** in `projects/index.html` pointing to your new file:

```html
<article class="proj-card">
  <div class="proj-card-img">
    <div class="proj-card-placeholder-art">⚙️</div>
  </div>
  <div class="proj-card-body">
    <div class="proj-card-tags">
      <span class="tag">Your Tag</span>
    </div>
    <h2 class="proj-card-title">Your Project Title</h2>
    <p class="proj-card-desc">Short description of the project.</p>
    <div class="proj-card-meta">
      <span>🗓️ 2024</span>
      <span>🏢 Company Name</span>
    </div>
    <a href="ims-implementation.html" class="proj-card-link">Read case study →</a>
  </div>
</article>
```

4. **Push to GitHub** — the site updates automatically.

---

## ✏️ Quick Edits

| What to change | Where |
|---|---|
| Name / title / tagline | `index.html` → `#hero` section |
| Email / phone | `index.html` → `#contact` section |
| LinkedIn URL | `index.html` → `#contact` section |
| Job experience | `index.html` → `#experience` section |
| Skills | `index.html` → `#skills` section |
| Colours / fonts | `css/style.css` → `:root` variables |

---

## 🎨 Design Tokens

Defined in `css/style.css` under `:root`:

```css
--navy:      #0F2340   /* Primary dark colour */
--gold:      #C9913D   /* Accent / highlight */
--cream:     #F8F6F1   /* Section background */
```

Change `--gold` to update the accent colour across the entire site.

---

Built with: HTML5 · CSS3 (custom properties, grid, flexbox) · Vanilla JS · Google Fonts (DM Serif Display + Inter + JetBrains Mono)
