# GitHub profile and arcade setup

This folder contains the files for the `Saif-nyt/Saif-nyt` profile repository.

## Publish the profile

Add the contents of this folder to the root of `https://github.com/Saif-nyt/Saif-nyt`, keeping the `.github/`, `arcade/`, and `assets/` paths intact. The README uses raw GitHub URLs for the banner and game preview; those images resolve after the files are pushed to the repository's `main` branch.

If this extracted folder is not already a Git repository, follow the commands in the final handoff to initialize it, set `main` as the branch, add the GitHub remote, commit, and push. Do not initialize a second repository if this directory is later placed inside a clone.

## Publish the arcade game with GitHub Pages

The static game entry point is `arcade/index.html`; it has no build step or external runtime dependencies.

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Set the branch to **`main`** and the folder to **`/(root)`**, then save.
4. After GitHub Pages finishes publishing, open <https://saif-nyt.github.io/Saif-nyt/arcade/>.

The README links to this URL and displays a GIF preview because GitHub README files do not execute JavaScript.

## Generate the contribution snake

The workflow at `.github/workflows/snake.yml` runs daily and can also be started manually from the repository's **Actions** tab. It publishes only the generated SVGs to the `output` branch; it does not push to or replace `main`.

For the workflow's `GITHUB_TOKEN` to publish the `output` branch:

1. Open **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions** and save.
3. In **Actions**, select **Generate contribution snake**, choose **Run workflow**, and start it on `main`.
4. After a successful run, confirm that `output` contains `github-contribution-grid-snake.svg` and `github-contribution-grid-snake-dark.svg`. The README references the dark SVG on that branch.

The scheduled job runs at 00:17 UTC. GitHub may take a short time to display a newly generated image.

## Notes

- The live follower/star badges, contribution streak graphic, and typing animation are served by external image services and may occasionally be rate-limited or unavailable.
- The project descriptions and skills in the README are based on the linked public portfolio and project pages; check them before publishing if those sites change.
