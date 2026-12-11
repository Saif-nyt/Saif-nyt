# Saif's GitHub Profile README — Setup

## 1. Put this in your profile repository

Your GitHub profile repository must be named exactly `Saif-nyt` (same as your username).

1. Open or create https://github.com/Saif-nyt/Saif-nyt
2. Copy `README.md` to the repository root.
3. Copy the `assets/` folder to the repository root too.
4. Commit and push.

The README uses absolute raw URLs pointing to `main`, so the banner and arcade GIF will load once these files are pushed.

## 2. Publish the playable mini-game

The game lives in `arcade/index.html`.

1. Copy the `arcade/` folder into the profile repository.
2. Open repository **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then save.
5. The game should become available at `https://saif-nyt.github.io/Saif-nyt/arcade/`.

The README play button points to `https://saif-nyt.github.io/Saif-nyt/arcade/`, matching the location of `arcade/index.html`.

## 3. Enable the contribution snake

1. Copy `.github/workflows/snake.yml` into the repository.
2. In **Settings → Actions → General → Workflow permissions**, allow read and write permissions.
3. Open **Actions**, select **Generate contribution snake**, and run **Run workflow** once.
4. The action publishes generated SVGs to the `output` branch. The snake image may take a minute to appear.
5. If the action fails, check the workflow run logs and repository Actions permissions.

## 4. Important notes

- GitHub README does not run arbitrary JavaScript. The README therefore shows an animated GIF preview and links to a separate playable HTML5 game.
- The skill icons, typing animation, and stats cards are served by third-party image services. They can occasionally be rate-limited or unavailable.
- GitHub stats and language cards are dynamic and may not update instantly.
- The README includes only skills and projects already established in your profile context. Review each project description and link before publishing.
