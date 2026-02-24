# Publishing Wiki

GitHub wikis use a separate git repository:

- `<repo-url>.wiki.git`

For this repo, target:

- `https://github.com/Zachary1428/Attack-Animations-Framework.wiki.git`

## 1. Enable Wiki in GitHub

In repo settings, enable Wiki feature first.  
If wiki is disabled, `.wiki.git` will return "repository not found".

## 2. Clone Wiki Repo

```bash
git clone https://github.com/Zachary1428/Attack-Animations-Framework.wiki.git
```

## 3. Copy Pages

Copy files from this repo’s `wiki/` folder into the wiki repo root.

Recommended names:

- `Home.md`
- `Configuration-Reference.md`
- `Runtime-Profile-Scopes.md`
- `DarkTide-Integration.md`
- `Commands.md`
- `Troubleshooting.md`

## 4. Commit and Push

```bash
git add .
git commit -m "docs: add AAF wiki pages"
git push
```
