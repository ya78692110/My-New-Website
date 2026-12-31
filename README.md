<div align="center">

# `yasir-khaskheli/portfolio`

A zero-dependency personal portfolio engineered for fast cold loads, minimal visual noise, and direct static hosting.

[![HTML5](https://img.shields.io/badge/HTML5-0B0F14?style=flat-square&logo=html5&logoColor=E34F26)](#architecture)
[![CSS3](https://img.shields.io/badge/CSS3-0B0F14?style=flat-square&logo=css3&logoColor=1572B6)](#architecture)
[![JavaScript](https://img.shields.io/badge/JavaScript-0B0F14?style=flat-square&logo=javascript&logoColor=F7DF1E)](#architecture)
[![Deployment](https://img.shields.io/badge/GitHub%20Pages-0B0F14?style=flat-square&logo=github&logoColor=34D399)](#deployment)

[Architecture](#architecture) · [Design System](#design-system) · [Repository Layout](#repository-layout) · [Deployment](#deployment)

</div>

---

## Architecture

- **Runtime:** Pure browser-native HTML, CSS, and JavaScript with no bundler or framework overhead.
- **Navigation Model:** Single-page section routing (`Home`, `About`, `Resume`, `Portfolio`) with low-latency DOM transitions.
- **Asset Strategy:** Static local media and document assets served directly from the origin without third-party CDN dependencies.

## Design System

| Layer | Specification |
| :--- | :--- |
| Surface | Matte slate-black (`#0B0F14`–`#111827`) |
| Accent | Signal cobalt / emerald status indicators |
| Typography | High-contrast display headings paired with tracked UI labels |
| Layout | Centered hero framing with restrained action hierarchy |

## Repository Layout

```text
.
├── index.html
├── assign.pdf
├── clf.pdf
├── sue.pdf
├── bg1.jpg
├── collage.png
├── high.jpg
├── nice1.jpg
├── skills.png
└── yasir1.jpg
