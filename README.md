# LINS Valve Blog — SEO Content Workspace

Employee workspace for creating SEO blog articles for [linsvalve.com](https://www.linsvalve.com).

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/linkevi2/Lins-Valve-Blog.git
cd Lins-Valve-Blog

# 2. Create a new branch for your article
git checkout -b article/your-article-name

# 3. Open Claude Code
claude

# 4. Tell Claude what article to write
# Claude will read CLAUDE.md and follow the workflow automatically

# 5. Preview locally
npx serve . -p 8080

# 6. Submit for review
git add .
git commit -m "Add article: Your Article Title"
git push origin article/your-article-name
gh pr create
```

## Folder Structure

```
articles/           ← Blog article HTML files (your main workspace)
article-images/     ← SVG diagrams and illustrations for articles
templates/          ← Article HTML template (do not modify)
seo-workspace/      ← Content calendar, keyword tracker, daily log
CLAUDE.md           ← AI working rules (do not modify)
```

## Rules

1. **Never push to main** — always create a branch and PR
2. **Kevin approves all PRs** — nothing goes live without his review
3. **Follow CLAUDE.md** — read it before starting work
4. **One article per PR** — makes review easier
