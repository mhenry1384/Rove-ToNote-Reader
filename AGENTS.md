# Rove ToNote Reader

Read and follow the shared rules in [../../dotfiles/AGENTS.md](../../dotfiles/AGENTS.md) first (git, builds, version numbers, Android and web-app conventions). This file only has what is specific to this project.

- The version is `APP_VERSION` in `version.js`, shown next to the app name. It also names the
  service-worker cache, so installed copies pick up new files.

## Scope
- The app is read-only. It must never write to Google Drive or to `.tonote` files, and it only asks
  for the `drive.readonly` scope.
- The `.tonote` format is defined by Rove ToNote (`C:\Users\mhenr\Documents\Code\NodeJs\Rove ToNote`,
  see `src/document/`). Keep parsing in `app.js` in step with it.
