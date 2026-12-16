# A-Frame scene template

A minimal A-Frame scene to start from: an environment, a camera, and one box.

- `index.html`: the page, with the environment and camera.
- `scene.html`: the scene content, loaded into the page by `components/load-fragment.js`. Edit the scene here.
- `components/`: small A-Frame components (`start-experience`, `linear-animation`, `load-fragment`).

## Edit the scene

Open the scene in [aframe-git-editor](https://github.com/CMCRobotics/aframe-git-editor):

1. Put this folder in the editor's project directory (or clone this template there).
2. Start the editor and open `http://localhost:3000`.
3. Press `CTRL + ALT + I` to open the A-Frame Inspector, make your changes, and click the floppy disk icon to save them to `index.html`.

The Inspector saves to `save` on the editor server, which is set in `index.html`. Keep that setting when you change the page.

## Use it in a browser

Open `index.html` through any web server. Without the editor, the Inspector's save button will not work.

## License

[CC0 1.0](LICENSE).
