# face-reader

Live face reader that runs entirely in the browser: recognizes an enrolled face, estimates age and mood (facial expression) from the camera feed.

Open: https://leosul.github.io/face-reader/

- Built on [@vladmandic/face-api](https://github.com/vladmandic/face-api) 1.7.15 (MIT); model weights are bundled in `model/` as base64 JSON.
- No images leave the device. The enrolled face descriptor is saved only in the browser's localStorage.
- Age and mood are rough estimates; don't use them for decisions.
