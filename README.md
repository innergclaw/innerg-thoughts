# InnerG Thoughts

Personal thought space with InnerG branding.

## Run Locally

```bash
cd ~/clawd/projects/innerg-thoughts

# Option 1: Python
python3 -m http.server 8080 --bind 0.0.0.0

# Option 2: Node
npx serve . -p 8080
```

Then access via:
- **Local:** http://localhost:8080
- **Phone (Tailscale):** http://100.x.x.x:8080 (find your IP with `tailscale ip`)

## Add a New Thought

1. Create a new HTML file in `thoughts/`:

```bash
cp thoughts/ai-wont-wait.html thoughts/my-new-thought.html
```

2. Edit the content
3. Add a card to `index.html` in the `.thoughts-grid` section

## Structure

```
innerg-thoughts/
├── index.html          # Main page with thought grid
├── style.css           # Shared styles
├── thoughts/           # Individual thought pages
│   └── ai-wont-wait.html
└── README.md
```

## Deploy to GitHub Pages

```bash
cd ~/clawd/projects/innerg-thoughts
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/innergclaw/innerg-thoughts.git
git push -u origin main
```

Then enable GitHub Pages in repo settings.

---

**Built with InnerG branding.** Terminal aesthetic. Dark mode. Green accents.
