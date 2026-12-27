# Hi, I'm Tirivikiraman

Master Sensor Systems, Karlsruhe. I work on robotics with ROS 2, and I like simulations that run directly in the browser.

[LinkedIn](https://www.linkedin.com/in/tirivikiraman-bashyam-657a12200) · [GitHub](https://github.com/thiruvikiram)

---

## 🤖 UR10e Robot Simulator

A UR10e robot arm that picks and places parts live in the browser, with real physics and three camera views. It is the web version of my ROS 2, Gazebo and MoveIt 2 project.

**[▶ Open the live demo](https://thiruvikiram.github.io/ur10e-robot-simulator/)** · [Project page](https://github.com/thiruvikiram/ur10e-robot-simulator)

[![The robot picks the red cube and drops it in the bin](https://raw.githubusercontent.com/thiruvikiram/ur10e-robot-simulator/main/docs/demo.gif)](https://thiruvikiram.github.io/ur10e-robot-simulator/)

---

## 🎯 Object tracking with a Kalman filter

A MATLAB seminar project. It finds a moving person in a video and follows the position with a Kalman filter, even when the measurement is noisy.

**[Open the project](https://github.com/thiruvikiram/Kalman)**

[![Finding the person: frame, difference and largest area](docs/kalman_detect.png)](https://github.com/thiruvikiram/Kalman)

*Video picture: sample video from MathWorks.*

---

## 🚌 Karlsruhe Bus Service

A 3D driving simulator of Karlsruhe. Drive a bus, a tram or an ICE train from the driver's seat. It is free and needs no download.

**[▶ Open the live demo](https://thiruvikiram.github.io/thiruvikiram/)**

[![Driving the bus through Karlsruhe](docs/bus.gif)](https://thiruvikiram.github.io/thiruvikiram/)

| Start page with Karlsruhe Palace | Tram line 1 at night |
|---|---|
| ![Start page with Karlsruhe Palace](docs/start.jpg) | ![Tram line 1 at night](docs/tram.jpg) |

### Features

| | |
|---|---|
| **Lines to drive** | Bus 10 to Pforzheim on the B10, tram 1, tram S5, the ICE to Frankfurt, and two smaller bus lines |
| **Real map data** | Road, tracks, stops, houses and trees come from open data. The longer lines are made shorter. |
| **Real time and weather** | Daylight, time and weather can follow Karlsruhe live |
| **Driver's cab** | Speed, map, doors, indicators, lights, wipers and horn, by keyboard or by clicking the buttons |

### Controls

| Key | What it does |
|---|---|
| `↑` `↓` | Drive and brake |
| `←` `→` | Steer the bus |
| `Space` | Strong brake |
| `O` | Doors |
| `C` | Change the view |
| `Esc` | Break |

### Run it on your computer

```
git clone https://github.com/thiruvikiram/thiruvikiram
cd thiruvikiram
python3 -m http.server 8000
```

Then open http://localhost:8000 in the browser.

### Data and credits

- Roads, tracks and stops: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL), edited
- Houses, ground and streets of tram 1: LGL-BW (2026), [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0), www.lgl-bw.de, edited
- Trees of tram 1: Stadt Karlsruhe (2026), [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0), edited
- Fields and forests of the ICE line: [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org)
- Weather: [Open-Meteo](https://open-meteo.com) (CC BY 4.0). 3D: three.js (MIT). The sound credits are on the start page under "Credits".

Private hobby project, not connected to VBK, AVG, KVV or Deutsche Bahn. Built with the help of AI (Claude).
