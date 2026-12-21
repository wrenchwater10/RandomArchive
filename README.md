# Random Archive

A one-button website that takes you to a random item on [archive.org](https://archive.org) (the Internet Archive itself, not the Wayback Machine).

## Features

- Choose Anything, Audio, Images, Video, Books and texts, Software or Old web collections
- Gore is hidden by default and can be allowed with a toggle; the sexual content filter is always on
- Narrow results by keywords, year range and file type
- History with saved favourites, copy link, remembered search settings and an R shortcut
- No fixed list of links: items are looked up live
- A single `index.html` file with no build step, dependencies or API key

## How it works

The page asks the archive.org search API how many items match your choices. With 10,000 or fewer, it picks one with equal odds. With more, it tries random upload dates and picks an item from one of them.

## Publish with GitHub Pages

1. Upload `index.html` and `README.md` to a public repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Visit `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` after a minute or two.

## Run locally

Open `index.html` in a web browser. You need an internet connection.

## Content warning

Results come from public uploads. A keyword filter skips many adult items but can't catch everything, so some may still be strange, offensive or not safe for work.

## Disclaimer

This project is not affiliated with or endorsed by the Internet Archive.
