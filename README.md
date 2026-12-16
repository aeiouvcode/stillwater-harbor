# Stillwater

A real-time night harbor.

![Stillwater night harbor](docs/screenshot.jpg)

**Live:** https://aeiouvcode.github.io/stillwater-harbor/

## About

A 128x128 heightfield wave simulation with foam wake behind a moving boat and broken reflections of harbor lights. Drag to orbit, tap the water to send a ripple through it.

## Built with

Three.js r168, vendored locally at `vendor/three.module.js` with an SRI hash, and custom water shaders in one `index.html`.

## Run locally

```sh
git clone https://github.com/aeiouvcode/stillwater-harbor.git
cd stillwater-harbor
python3 -m http.server 8000
```

Then open http://localhost:8000.

No internet connection is needed: three.js is served from `vendor/`.
