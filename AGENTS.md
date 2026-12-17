# AGENTS.md

Guidance for coding agents working on this A-Frame scene template and on its use with [live-git-server](https://gitlab.cern.ch/cmcrobotics/live-git-server) and [aframe-git-editor](https://github.com/CMCRobotics/aframe-git-editor).

## What this repo is

A minimal A-Frame scene: an environment, a camera and one box.

- `index.html`: the whole scene, including the `<a-scene>` markup and the scripts it loads. It is the file the editor saves to.
- `components/ar-utils.js`: A-Frame components used by the scene (`start-experience`, `interactive-coral`, `world-root`).
- `README.md`: human-facing setup notes. Keep it in step with any change to how the template is used.

There is no build step, no `package.json` and no test suite. A-Frame, loglevel and the environment component are loaded from CDNs in `<head>`.

## Editing the scene

- Edit `index.html` by hand, or let the A-Frame Inspector save to it through aframe-git-editor. Do not rewrite the whole file when changing one entity.
- Give every entity you add or move a unique, valid DOM `id`. The editor's watcher can only write Inspector changes back to elements that have an id.
- Keep these parts of `index.html` unchanged unless the task is specifically about them:
  - `window.AFRAME_INSPECTOR_CONFIG = { saveEndpoint: "save" }`. The Inspector posts to this relative endpoint on the editor server.
  - `inspector="url: aframe-inspector.min.js"` on `<a-scene>`. The editor serves this file.
  - The `start-experience` attribute on `<a-scene>`.
- Add new A-Frame components under `components/` and load them with a `<script>` tag in `<head>`, after A-Frame itself.
- Components register with `AFRAME.registerComponent` and log through `window.log.getLogger(...)`. Follow that pattern.
- `start-experience` looks for `#startOverlay` and `#world-root`. Neither exists in `index.html`, so those lookups are no-ops today. Do not remove them without checking the components that depend on them.
- Do not add a build tool, bundler or npm dependency. Keep the scene openable by any static web server.

## Working with live-git-server

The template is pushed to a live-git-server repo, and the server publishes it as a live page.

- URL pattern for pushes: `https://<git-server-host>/git/<user>/<project>.git`. Use the real host and names the user gives you. Do not invent them.
- Live view after a push: `https://<git-server-host>/live/<user>/<project>/index.html`. The server checks out the pushed files there in a post-receive hook.
- **Push to `main`.** live-git-server sets `HEAD` to `refs/heads/main` for new repos, and its post-receive hook checks out `HEAD`. A push to any other branch will not update the live page.
- Never embed a token in a remote URL. Send it as a header for one command:
  ```bash
  git -c http.extraHeader="Authorization: Bearer $GIT_AUTH_TOKEN" push https://<git-server-host>/git/<user>/<project>.git main
  ```
  Basic auth (`https://<user>:<token>@host/...`) also works, but it puts the token in shell history and in `git remote -v`. Prefer the header form.
- Force pushes are fine for these personal repos.
- Never commit tokens. Do not commit `.env`; it is gitignored and holds `GIT_REMOTE_URL` and `GIT_AUTH_TOKEN`.

## Working with aframe-git-editor

- The editor clones this template into its `project/` directory when that directory is empty, then runs `git init -b main` there and removes the template's `.git`. Its own commits and pushes come from that fresh repo.
- The editor's `/save` endpoint writes changes to `index.html`, then commits and pushes `HEAD` to `main` on `GIT_REMOTE_URL` if both `GIT_REMOTE_URL` and `GIT_AUTH_TOKEN` are set in the editor's `.env`. The push uses `--force`, which is acceptable here because these repos are personal version control, not shared.
- Run the editor with `bun dev` from the editor folder, then open `http://localhost:3000`. Press `CTRL + ALT + I` to open the Inspector.

## Checks before you finish

There are no automated tests here. Before you report a change as done:

1. Confirm `index.html` is well formed. Every tag closes, and the `<script>` tags and `components/ar-utils.js` path still resolve.
2. Open `index.html` through a static web server and check the browser console for errors. Note that the CDN scripts need network access.
3. If you touched the save path, check that every entity you changed has a unique `id`, and that `AFRAME_INSPECTOR_CONFIG` and the `inspector` attribute are intact.
4. If you pushed, load the live URL and confirm the change is visible. If it is not, check that the push went to `main`.

Report what you ran and what you saw. If you could not load the page or reach the server, say so.

## Conventions

- Keep the license as CC0 1.0 (`LICENSE`). Do not add a different license header to files.
- Keep changes small and focused. The template is a starting point for workshops, so readability matters more than cleverness.
- Commit only when asked.
