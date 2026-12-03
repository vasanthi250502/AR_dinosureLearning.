# AR Dinosaur Learning World — Docker version

This package runs the website and Java Spring Boot API in separate Docker containers.

## Project layout

- `frontend/` — HTML, CSS, JavaScript, Three.js AR page and Nginx configuration
- `backend/` — Java 17 Spring Boot REST API
- `docker-compose.yml` — starts both containers together

## 1. Before running

Install Docker Desktop and make sure it is running.

**Important: the six GLB model files were not included in the four files uploaded for conversion.**
Copy your existing model files into `frontend/assets/models/` with these exact names:

- `trex.glb`
- `triceratops.glb`
- `stegosaurus.glb`
- `parasaurolophus.glb`
- `velociraptor.glb`
- `ankylosaurus.glb`

Without those files, the website and API can start, but the 3D dinosaurs will not render.

## 2. Start the project

Open this `AR-Dinosaur-Docker` folder in VS Code. Open the terminal in the folder containing `docker-compose.yml`, then run:

```bash
docker compose up --build
```

Wait until both services finish starting.

## 3. Open the website

Visit:

http://localhost:8081

The frontend calls `/api/dinosaurs`; Nginx forwards that request to the Java backend container.

To test the API directly through the frontend proxy, visit:

http://localhost:8081/api/dinosaurs

## 4. Stop the project

In the terminal, press `Ctrl + C`, then run:

```bash
docker compose down
```

## Notes

- Open the site through `http://localhost:8081`, not by double-clicking `index.html`.
- Camera access is normally permitted on localhost. Allow camera permission in your browser.
- The AR page imports Three.js from a CDN, so internet access is needed when loading the AR page.
- This Docker package includes a compatible Spring Boot API scaffold because the Java backend source files were not among the uploaded files. If you already have a more complete backend, its source can replace this scaffold after checking the API response format.
