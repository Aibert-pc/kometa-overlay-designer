# Kometa Overlay Designer

A browser-based editor for [Kometa](https://kometa.wiki) overlay files and `config.yml`. Position overlays visually, see a preview, and take the YAML with you.

**Open it:** https://aibert-pc.github.io/kometa-overlay-designer/

This is an unofficial tool and is not affiliated with the Kometa team.

## Screenshots

**Overlay designer**

![Overlay controls on the left, poster preview top right, YAML editor bottom right](docs/overlay-designer.png)

**Kometa icon picker**

![Grid of Kometa's default rating icons with category and search filters](docs/icon-picker.png)

**config.yml designer**

![Config controls, a summary of each library's files, and the config.yml editor](docs/config-designer.png)

## Overlay designer

- Add text, backdrop, image and blur overlays
- Set position, font, colour, padding, corner radius, grouping, queues and suppression with form controls
- Drag overlays on a poster (1000×1500), background or title card (1920×1080), or album (1000×1000) canvas
- Preview against your own artwork
- Browse and search the default overlay images that ship with Kometa
- Edit the YAML directly; valid changes update the controls

## config.yml designer

- Plex and TMDb connection settings
- Libraries, with your own files and Kometa's default overlays and collections
- Global settings and the common optional services
- A summary of what each library receives, with the arguments to run it on its own

## Using the output

1. Download the overlay file (`MyOverlays.yml`) and put it in your Kometa `config` folder.
2. Reference it under a library in `config.yml`:

   ```yaml
   libraries:
     Movies:
       overlay_files:
         - file: config/MyOverlays.yml
   ```

3. Validate it before a real run:

   ```bash
   docker run --rm -it -v "$PWD/config:/config" kometateam/kometa \
     --validate-file /config/MyOverlays.yml
   ```

Try new overlays on a small test library first.

## Limitations

- The preview is an approximation and has not been compared pixel for pixel with Kometa's renderer.
- Templates and dynamic queues are not drawn.
- Only Roboto Medium and Inter (Regular, Medium, Bold) are embedded. Other fonts may look different.
- Editing through the controls rewrites the YAML, which drops comments and anchors. Keep a backup of hand-written files.
- Rules and default images are a snapshot of Kometa 2.5.5 (commit `32969e2`).

## Privacy

Everything runs in your browser. There is no backend, and the page makes no requests to third-party services.

Your work is saved in the browser's local storage. In `config.yml` mode, values that look like credentials are blanked before saving, but this detection is not guaranteed. Prefer Kometa's environment variable placeholders such as `<<plextoken>>` (set `KOMETA_PLEXTOKEN`). Never commit a real `config.yml` to a public repository.

## Running it yourself

There is no build step. Clone the repository and serve the folder:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

| Path | Contents |
|---|---|
| `index.html` | The application |
| `icons/` | Packed default overlay images and their index |
| `vendor/` | js-yaml |
| `docs/` | README screenshots |

## Feedback

Bug reports are welcome in [Issues](https://github.com/Aibert-pc/kometa-overlay-designer/issues). If a preview differs from what Kometa renders, please include the YAML and a screenshot of each, with credentials removed.

## Credits

- [Kometa](https://github.com/Kometa-Team/Kometa): default overlay images, MIT licence (`icons/KOMETA-LICENSE.txt`). Logos remain the property of their owners.
- [js-yaml](https://github.com/nodeca/js-yaml): MIT licence (`vendor/js-yaml-LICENSE.txt`).
- Fonts: [Roboto](https://www.apache.org/licenses/LICENSE-2.0) (Apache 2.0) and [Inter](https://scripts.sil.org/OFL) (SIL OFL 1.1, copyright 2020 The Inter Project Authors).
