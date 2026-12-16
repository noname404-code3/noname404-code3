# LILAX GitHub profile README

## Install

1. Open the repository named `noname404-code3` on GitHub. This must be a **public** repository with the same name as your GitHub username for GitHub to show the README on your profile.
2. Replace the repository's root `README.md` with the one in this package.
3. Upload the complete `assets/` folder and keep the filenames unchanged. The animated banner and logo are loaded from these local files.
4. Upload `.github/workflows/contribution-snake.yml`.
5. Open the repository's **Actions** tab, select **Generate contribution snake**, and click **Run workflow**.
6. After the first successful run, the workflow creates/updates the `output` branch. The contribution snake will then appear in the README.

## Notes

- The animated banner is stored locally in `assets/lilax-animated-background.gif`, so it does not depend on a third-party image host.
- The typing animation, skill icons, stats cards, streak card, and follower badge use external services. If one of those services is temporarily rate-limited or unavailable, the rest of the profile still renders.
- GitHub profile READMEs support Markdown, images, and GIFs, but do not support custom page CSS or JavaScript. The animated GIF is used for the moving background effect.
- No repository changes are pushed automatically by this package. Upload the files to GitHub to publish them.
