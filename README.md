# A-Frame scene template

A minimal A-Frame scene to start from: an environment, a camera and one box, all in `index.html`.

- `index.html`: the scene. Edit it with the A-Frame Inspector, or by hand.
- `components/ar-utils.js`: the `start-experience` component used by the scene.

## Edit the scene

Open the scene in [aframe-git-editor](https://github.com/CMCRobotics/aframe-git-editor):

1. Put this folder in the editor's project directory (or clone this template there).
2. Start the editor and open `http://localhost:3000`.
3. Press `CTRL + ALT + I` to open the A-Frame Inspector, make your changes, and click the floppy disk icon to save them to `index.html`.

The Inspector saves to `save` on the editor server, which is set in `index.html`. Keep that setting when you change the page.

## Use it with live-git-server

This template is meant to be used with [live-git-server](https://gitlab.cern.ch/cmcrobotics/live-git-server). That server is a git server that publishes each pushed repo as a live web page. The editor saves your changes to it, and the scene is then visible to anyone at a URL like:

```
https://cmc-live.app.cern.ch/live/<user>/<project>/index.html
```

Pushes go to:

```
https://cmc-live.app.cern.ch/git/<user>/<project>.git
```

Set that push URL as `GIT_REMOTE_URL` in the editor's `.env`. Publishing needs a token for the user, set as `GIT_AUTH_TOKEN`.

## Use it in a browser

Open `index.html` through any web server. Without the editor, the Inspector's save button will not work.

## License

[CC0 1.0](LICENSE).
