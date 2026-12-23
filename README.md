---
permalink: README.html
---

# twinsuniverse
Twinsun Universe - an Encyclopedia for Little Big Adventure

# Run

Requires Node.js 24 (the version CI uses).

> npm ci

> npm start

# Build

The site is written to `dist/`, including the wiki assets.

> make build

Pushing to `main` builds and deploys the site to GitHub Pages.

# Convert

The MediaWiki XML dump is no longer in the working tree. Restore it from Git history first:

> git show a9b4e73:tools/Twinsuniverse+Wiki-20240224210343.xml > tools/Twinsuniverse+Wiki-20240224210343.xml

Create mediawiki files

> git tag start

> git checkout -b import_branch

> python3 xml_to_git.py -i Twinsuniverse+Wiki-20240224210343.xml

Once all commit history is imported, convert to markdown

> python3 mediawiki_to_md.py -i wiki


# Tool

Original tool modified from: https://github.com/peterjc/mediawiki_to_git_md
