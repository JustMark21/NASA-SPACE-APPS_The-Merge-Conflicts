# Hazardous Asteroid Tracker (NASA Space Apps Challenge 2025)

Team project by **The Merge Conflicts** at the 2025 NASA Space Apps Challenge. I led the team. The project won a local nomination and was shown in the dome at the American Museum of Natural History.

Commits by Bronister12 are mine, from my earlier GitHub account.

## What it does

It tracks potentially hazardous asteroids with live data from NASA's Near Earth Object Web Service (NeoWs).

- **C++ web server** ([WebServer/](WebServer/)): asks the NASA API for asteroids passing Earth between two dates and sends the results to the web page. With `hazardous=true`, the server keeps only the potentially hazardous ones. Built with cpp-httplib and nlohmann/json.
- **Web page** ([WebServer/public/](WebServer/public/)): the "Impact Terminal" front end that shows the results.
- **OpenSpace scene** ([openspace/](openspace/)): orbits of three hazardous asteroids (Apollo, Icarus, 2010 PK9) for the OpenSpace astronomy software, plus a Python script that turns orbital elements into OpenSpace files.
- **Browser game** ([play it](https://justmark21.github.io/NASA-SPACE-APPS_The-Merge-Conflicts/)): a small game that creates its asteroids from real NeoWs data (size, speed, approach distance).

## Run the server

    cd WebServer
    docker build -t asteroid-tracker .
    docker run -p 8080:8080 -e NASA_API_KEY=your_key asteroid-tracker

Then open http://localhost:8080. Without a key it falls back to NASA's DEMO_KEY, which has a low rate limit. A free key is available at https://api.nasa.gov.
