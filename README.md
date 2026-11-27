# Marooned on Mars

A 3D Mars survival game built for the NASA International Space Apps Challenge 2026. You are stranded in Jezero crater: harvest tomatoes, call Earth from the base radio, shelter from a solar flare, run the Curiosity instruments, drive the rover and fly the ARES-C aircraft.

Single-page game (Three.js r128), no build step. Serve the folder with any static server (`python3 -m http.server 8000`) and open `index.html`.

Terrain: NASA Mars Trek elevation export (about 400 m of Jezero); land beyond that tile is generated procedurally. Curiosity is built from NASA's official 3D model. The ARES-C aircraft is fictional, inspired by NASA's ARES concept.
