# Kometa overlay designer

Static page for designing [Kometa](https://kometa.wiki) overlay files and `config.yml`. No build step or backend.

## Run locally

    python3 -m http.server 8080

## Publish with GitHub Pages

Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Notes

- Unofficial. Not affiliated with the Kometa team.
- Rules and default images are a snapshot of Kometa 2.5.5 (commit 32969e2).
- Do not commit a real `config.yml` to this repository.

## Third-party material

- Default overlay images: Kometa, MIT licence (`icons/KOMETA-LICENSE.txt`). Logos remain the property of their owners.
- js-yaml: MIT licence (`vendor/js-yaml-LICENSE.txt`).
- Embedded fonts: Roboto (Apache 2.0, https://www.apache.org/licenses/LICENSE-2.0) and Inter (SIL OFL 1.1, copyright 2020 The Inter Project Authors, https://scripts.sil.org/OFL).
