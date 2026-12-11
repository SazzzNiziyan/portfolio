# Sajal Singh · Sazzz Niziyan: Filmmaker & Software Engineer

An interactive 3D watercolor portfolio. Each chapter is a paper diorama of a film or project. Painted cutouts pop up from the page, colour spreads in like ink, and the camera travels between scenes. Hold on a scene, or choose **• Open the lens aperture**, to open its screening room.

| Chapter | |
|---|---|
| I · Unsettled | Independent short film (2026) |
| II · Degree | Nominated, Ahmedabad International Film Festival; Winner, College Film Festival (Pixel8s) |
| III · Bithoor: My Last Vlog | Personal travel essay |
| IV · Echo Frames & Check | Micro-cinema, including *The Letter* |
| V · Architecture & Code | Full-stack, backend systems, cloud & GenAI |

## Built with

- A single `index.html` file: Three.js (r128) with custom GLSL watercolor shaders, the Web Audio API, and Tailwind CSS from a CDN.
- Painted cutouts in `assets/` (WebP with transparency).

## Run locally

Browsers block WebGL from reading local images on `file://` pages, so serve the folder first:

```bash
npx serve .
# or
python -m http.server 8080
```

Then open the URL it prints (for `python -m http.server 8080`, that's http://localhost:8080/).

## Contact

**Sajal Singh**: [LinkedIn](https://linkedin.com/in/sajal1806) · [GitHub](https://github.com/SazzzNiziyan) · YouTube / Instagram: @sazzz_niziyan
