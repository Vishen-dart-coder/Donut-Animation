<div align="center">

# 🍩 Halftone Donut

**A raymarched torus rendered as a 45° newspaper halftone.**

Drag to spin · adaptive quality · 60 FPS canvas

<img src="donut-readme.gif" alt="Animated halftone donut" width="460">

</div>

<p align="center">
  <img src="https://img.shields.io/badge/TanStack_Start-101?logo=react&logoColor=white&color=0ea5e9" alt="TanStack Start">
  <img src="https://img.shields.io/badge/React_19-101?logo=react&logoColor=white&color=149eca" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-101?logo=typescript&logoColor=white&color=3178c6" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS_v4-101?logo=tailwindcss&logoColor=white&color=06b6d4" alt="Tailwind CSS v4">
  <img src="https://img.shields.io/badge/HTML5_Canvas-101?logo=html5&logoColor=white&color=e34f26" alt="HTML5 Canvas">
</p>

---

## 📰 Overview

This project is a modern, browser-native tribute to the classic spinning ASCII donut. Instead of characters, it prints the torus with thousands of halftone dots sized by luminance — like a vintage newspaper photograph coming to life.

| Feature | What it does |
| --- | --- |
| 🎯 **Classic Geometry** | Faithful torus geometry and lighting from the original donut.c |
| 🔮 **Sphere Tracing** | Analytic torus SDF with a bounding-sphere gate and silhouette AA |
| 🎨 **Halftone Screen** | 45° rotated dot lattice with bilinear luminance sampling |
| 🧠 **Adaptive Quality** | Grid density steps up or down based on measured frame time |
| 👆 **Interactive Spin** | Pointer drag adds momentum; reduced-motion fallback included |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone <this-repository-url>
cd <repository-name>

# Install dependencies
npm i

# Run the dev server
npm run dev

# Open http://localhost:8080
