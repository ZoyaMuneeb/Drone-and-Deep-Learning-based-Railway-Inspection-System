# 🚁 Drone and Deep Learning-Based Railway Inspection System

> **Senior Design Project** — American University of Sharjah, College of Engineering  
> 🏆 **2nd Place** — Senior Design Competition, College of Engineering, AUS (2025)

A full-stack automated railway inspection system that combines **drone surveillance** with **deep learning-based fault detection** to identify defects in railway tracks in real time. The system achieves approximately **97% fault detection accuracy** using the TinyViT vision transformer architecture, and presents results through an interactive web dashboard.

---

## 📌 Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Model Details](#model-details)
- [Results](#results)
- [Team](#team)
- [License](#license)

---

## Overview

Railway track inspection is traditionally performed manually — a slow, expensive, and dangerous process. This system automates it by mounting a camera on a drone that flies along the track. Captured footage is fed into a deep learning model that classifies track conditions in real time, flagging defects for maintenance teams.

The web dashboard allows operators to upload footage or images, trigger inference, and view detection results with fault classification and confidence scores — all without needing to physically inspect the track.

---

## System Architecture

```
Drone Footage / Image Input
        │
        ▼
┌───────────────────┐
│  Python ML Model  │  ← TinyViT (Vision Transformer)
│  (scripts/)       │     trained on railway defect dataset
└───────┬───────────┘
        │ inference results (JSON)
        ▼
┌───────────────────┐
│  Node.js Backend  │  ← Express server, REST API
│  (server.js)      │     controllers/, routes/, models/
└───────┬───────────┘
        │
        ▼
┌───────────────────┐
│  Web Dashboard    │  ← HTML/CSS/JavaScript
│  (public/)        │     upload interface + results display
└───────────────────┘
```

---

## Key Features

- 🛤️ **Automated fault detection** — identifies defects in railway tracks from drone-captured images
- 🤖 **TinyViT deep learning model** — lightweight vision transformer optimised for edge deployment, achieving ~97% accuracy
- 🌐 **Web dashboard** — upload images or video frames and view classified results in the browser
- 📡 **REST API** — Node.js/Express backend serves model inference results as structured JSON
- 🧪 **Test data included** — sample railway images provided for immediate testing

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Deep Learning Model | Python, TinyViT (Vision Transformer), PyTorch |
| Backend Server | Node.js, Express.js |
| Frontend Dashboard | HTML5, CSS3, JavaScript |
| Data / Inference | Python scripts, JSON |
| Hardware (deployment) | Drone with camera module |

---

## Project Structure

```
Drone-and-Deep-Learning-based-Railway-Inspection-System/
│
├── controllers/        # Express route handler logic
├── models/             # Data models and schema definitions
├── routes/             # API route definitions
├── public/             # Frontend — HTML, CSS, JavaScript dashboard
├── scripts/            # Python ML scripts — model inference and preprocessing
├── test_data/          # Sample railway track images for testing
│
├── server.js           # Main Express server entry point
├── package.json        # Node.js dependencies and scripts
├── package-lock.json   # Locked dependency versions
├── LICENSE             # MIT License
└── README.md           # This file
```

---

## Getting Started

### Prerequisites

Make sure you have the following installed on your machine:

- **Node.js** (v18 or higher) — [download here](https://nodejs.org/)
- **Python** (v3.8 or higher) — [download here](https://www.python.org/downloads/)
- **pip** (comes with Python)
- **Git** — [download here](https://git-scm.com/)

Check your versions by running:
```bash
node --version
python --version
pip --version
```

---

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/ZoyaMuneeb/Drone-and-Deep-Learning-based-Railway-Inspection-System.git
cd Drone-and-Deep-Learning-based-Railway-Inspection-System
```

**2. Install Node.js dependencies**
```bash
npm install
```

**3. Install Python dependencies**
```bash
pip install torch torchvision timm pillow numpy
```

> If you're using a virtual environment (recommended):
> ```bash
> python -m venv venv
> source venv/bin/activate        # Mac/Linux
> venv\Scripts\activate           # Windows
> pip install torch torchvision timm pillow numpy
> ```

---

## Running the Application

**Start the server:**
```bash
node server.js
```

Then open your browser and navigate to:
```
http://localhost:3000
```

You should see the railway inspection dashboard. From there you can:
1. Upload a railway track image (use samples from `test_data/` to try it out)
2. Submit it for inference
3. View the fault detection result and confidence score

---

## Model Details

| Property | Detail |
|----------|--------|
| Architecture | TinyViT (Tiny Vision Transformer) |
| Task | Binary / multi-class image classification (fault vs. no fault) |
| Framework | PyTorch |
| Accuracy | ~97% on test set |
| Input | RGB images of railway tracks (captured via drone) |
| Output | Fault classification label + confidence score |

**Why TinyViT?**  
TinyViT is a lightweight variant of the Vision Transformer (ViT) architecture designed for deployment in resource-constrained environments — such as on-board drone hardware or edge devices. It delivers near state-of-the-art accuracy with significantly lower computational cost compared to full-size ViT models, making it well-suited for real-time inspection tasks.

---

## Results

- ✅ ~97% fault detection accuracy on the test dataset
- ✅ Successfully classified multiple defect types in railway track images
- ✅ Real-time inference served through a REST API
- 🏆 Awarded **2nd Place** at the AUS Senior Design Competition, College of Engineering (2025)

---

## Team

Developed by senior Computer Engineering students at the **American University of Sharjah** as a capstone senior design project.
**Gayatri Lakshmi**
**Elisha Mary Thomas**
**Sneha Athota**
**Zoya Muneeb**  
Computer Engineering Graduate, AUS  
[linkedin.com/in/zoya-muneeb](https://www.linkedin.com/in/zoya-muneeb/) · [github.com/ZoyaMuneeb](https://github.com/ZoyaMuneeb)


---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- American University of Sharjah, College of Engineering
- Senior Design supervisors and evaluators
- TinyViT paper authors for the open-source model architecture
