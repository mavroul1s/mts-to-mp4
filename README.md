# MTS to MP4

**[Open the app](https://mavroul1s.github.io/mts-to-mp4/)**

Drop `.mts` / `.m2ts` videos, save them as `.mp4`. Everything runs in your browser; nothing is uploaded.

- Video is copied bit for bit: same quality, resolution, frame rate and interlacing.
- Sound: converted to AAC 320 kbps so it plays everywhere.
- Subtitle tracks (the camera's date stamp) are not carried over.
- Files up to about 1.8 GB.

## Publish on GitHub Pages
`vendor/ffmpeg-core.wasm` is over GitHub's 25 MB web-upload limit, so push with git or GitHub Desktop.
Create an empty public repo, then run this inside the folder:

    git init && git add . && git commit -m "First version"
    git branch -M main
    git remote add origin https://github.com/mavroul1s/mts-to-mp4.git
    git push -u origin main

Then: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Run locally
    python3 -m http.server 8000

Then open http://localhost:8000. Double-clicking `index.html` does not work, because browsers block the converter for local files.

## Credits
Uses [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm). The wrapper is MIT; the bundled FFmpeg core is GPL-2.0-or-later.