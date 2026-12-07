# Physics-Conditioned Video Diffusion for Fusion Capsule Polishing: project page

Project page for the NeurIPS 2026 paper *Physics-Conditioned Video Diffusion with
Kinematic Priors for Fusion Capsule Polishing*.

Live page: https://shashankgalla.github.io/phy-cond-video-diff-icf-capsule-polishing-page/

## Local preview

```bash
python3 -m http.server 8000
```

then open `http://localhost:8000`, or just open `index.html` directly in a browser
(all asset paths are relative).

## Structure

- `index.html`, `style.css`, `script.js`: the page and its stat counters, methodology stepper, and
  BibTeX copy button
- `assets/img/`: figures, equation images (`eq/`), and footer logos (`logos/`)
- `assets/video/`: generated-video clips (H.264 mp4) and a tracking-demo GIF

Colours: Texas A&M maroon (`#500000`) is the primary colour; the secondary palette in `style.css`
(blue = speed, orange = slip, red = kinematic checks and limits, plus green and purple) matches the
method and evaluation figures and the poster.
