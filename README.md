# Bhuvanesh P · Developer Portfolio

[Live portfolio](https://bhuvaneshp63.github.io/Portfolio/) · [Résumé (PDF)](assets/Bhuvanesh-P.pdf) · [LinkedIn](https://www.linkedin.com/in/bhuvanesh-p-5255b3340/)

I’m a Computer Science and Engineering undergraduate at Kumaraguru College of Technology. I build full-stack applications with Java, Spring Boot, React and Node.js. This portfolio shows how I approach route planning, train reservations, civic services and predictive maintenance.

## Featured projects

Open a [project case study](https://bhuvaneshp63.github.io/Portfolio/#projects) to browse screenshots, explore the architecture and try an interactive example. The examples run in the browser using simulated data.

| Project | What it does | Live demo |
| --- | --- | --- |
| [ClimateGuard AI](https://github.com/BhuvaneshP63/climate-guard-ai) | Compares travel routes using weather and risk information. | [Plan a route](https://climateguard-q7az.onrender.com/route) |
| [The One Rail](https://github.com/BhuvaneshP63/the-one-rail) | Combines train search, visual berth selection and simulated ticket booking. | [Find a train](https://the-one-rail.vercel.app/) |
| [Smart Water Complaint Management](https://github.com/BhuvaneshP63/smart-water-complaint-system) | Lets residents report water issues and staff track assignments and escalations. | Portfolio example |
| [Vehicle Failure Prediction](https://github.com/BhuvaneshP63/Vehicle-Failure-Prediction) | Uses machine telemetry to estimate failure risk in a Streamlit dashboard. | Portfolio example |

## Explore the site

- Press **Ctrl + K** or **⌘ + K** to search sections and projects. Use the arrow keys and **Enter** to select a result.
- Choose **3D View** to explore the orbital scene. Drag to rotate, scroll to zoom and select a project node to open its case study.
- Press **Escape** to close a dialog or exit the 3D view. The project cards also work when WebGL is unavailable.

## Run locally

Clone the repository and start a static server with Python 3.

```sh
git clone https://github.com/BhuvaneshP63/Portfolio.git
cd Portfolio
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). You can also open `index.html` directly. No package installation, API keys or build step are required.

## Implementation and deployment

The site uses HTML, CSS and JavaScript. Three.js and OrbitControls power the animated scene. Fonts, scripts, screenshots and the résumé are served locally from `assets/`.

GitHub Pages publishes the root of `main`. Keep asset paths relative so they resolve under `/Portfolio/`. When updating the résumé, keep the HTML preview and [downloadable PDF](assets/Bhuvanesh-P.pdf) in sync.

The repository includes the [Three.js license](assets/three/LICENSE.txt) and [font licenses](assets/fonts/).
