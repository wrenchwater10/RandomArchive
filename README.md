# Random Archive

A one-button website that takes you to a random item on [archive.org](https://archive.org) (the Internet Archive itself, not the Wayback Machine).

## Features

- Choose Anything, Audio, Images, Video, Books and texts, Software or Old web collections
- Gore is hidden by default and can be allowed with a toggle; the sexual content filter is always on
- No fixed list of links: items are looked up live
- A single `index.html` file with no build step, dependencies or API key

## How it works

1. Picks a random upload date between 2002 and two days ago.
2. Asks the archive.org search API how many items of your chosen type were added that day.
3. Picks one of them at random and opens it in a new tab.

Items from quieter days come up somewhat more often than items from busy days. On days with more than 10,000 matches, only the first 10,000 can be picked.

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
