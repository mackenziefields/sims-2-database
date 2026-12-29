# Sims 2 Database

A pinboard for Sims 2 custom content and mods: a picture, a download link, and whether
each one is downloaded, installed or both.

It also has a **Gameplay** planner for rotational play: neighborhoods, their households and Sims,
whose turn is next, and a log of every turn.

The app is `index.html`, plus the planner's artwork and fonts in `assets/`: plain HTML, CSS and JavaScript, with no build step, server or account.

## Your pins

They are saved in the browser you use, and are never uploaded to this public repo.

**Syncing** is optional. It keeps pins in a separate **private** GitHub repo (`pins.json`, `game.json`, plus
one text file per picture in `pics/`), using a fine-grained key pasted in once per device and stored only in that browser.

- Changes save on the device first, then sync, so it works offline.
- Each pin, board, neighborhood, household and Sim is merged on its own. The newest edit wins, and a delete counts as an edit.
- Every sync is a commit in the private repo, so the full history is kept.

**Back up** and **Restore** work with or without syncing.

## Publishing

GitHub Pages serves the `main` branch as it is.

## Fonts

Old Standard TT, Courier Prime, Barlow Condensed, Glacial Indifference and Montserrat, each under the
[SIL Open Font License 1.1](https://openfontlicense.org).
