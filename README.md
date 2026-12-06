# Gesture Portal

Frame a live camera filter with two L-shaped hands. Try manga, color comic, and cyber scan.

[Live demo](https://www.legoliu.me/lab/gesture-portal/)

![Gesture Portal preview](./video-loop.gif)

## Run locally

In the repository root, start a static server:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://localhost:8000](http://localhost:8000). Camera mode needs browser permission and an internet connection to load the MediaPipe runtime and model. Use HTTPS when hosting remotely.

## How it works

MediaPipe Hand Landmarker tracks fingertips. Their positions define the window over which the browser composites the live filter.
