# National Solar Monitoring System (NSMS) Website

## Overview

The **National Solar Monitoring System (NSMS)** is a comprehensive web platform designed to track and analyze solar panel installations across India in real-time. Our system empowers government officials, project engineers, contractors, and citizens with accurate data and insightful analytics to accelerate solar adoption and optimize energy production.

---

## Prototype & Live Demo

You can explore the **interactive prototype** and live application hosted on Netlify:

- **Prototype:** [View Prototype](https://app.visily.ai/projects/28e003f1-d860-4ddf-854f-6886bec402ff/boards/2374508/presenter?play-mode=All+screens)
- **Live App:** [Access Live App](https://solar-mission-monitor-e5zlv11.public.builtwithrocket.new)

Experience real-time solar potential mapping, rooftop analysis, and batch assessments directly in your browser!

---

## Key Features

- 🌞 **Interactive Solar Maps:** Visualize building footprints and rooftop solar potential with detailed segmentation overlays.
- 🏠 **Single Roof Analysis:** Get precise estimates of usable rooftop area, expected annual energy generation (kWh/year), and recommended solar system size.
- 📊 **Batch Area Assessment:** Upload CSV or GeoJSON files to analyze solar suitability for neighborhoods, wards, or entire cities.
- 📈 **Comprehensive Analytics:** Access heatmaps, shadow analysis, and detailed reports at building, neighborhood, and state levels.
- 🛠️ **Audit Trail & Model Insights:** Track inference logs, model versions, and confidence scores for transparency and trust.
- 🔐 **Role-Based Access:** Tailored dashboards for public users, solar installers, and government administrators.
- 📥 **Exportable Reports:** Download detailed PDF and machine-readable JSON reports for easy sharing and record-keeping.

---

## Technology Stack

- **Frontend:** React.js, TailwindCSS, MapLibre/Leaflet, Recharts
- **Backend:** Node.js or FastAPI, PostgreSQL + PostGIS, Redis, S3 Storage
- **Machine Learning:** PyTorch/TensorFlow with UNet, Mask R-CNN, YOLOv8 models for rooftop and obstacle detection
- **Deployment:** Docker, Kubernetes, CI/CD pipelines, NGINX, Cloud Hosting (AWS/GCP/Azure/NIC Cloud), Netlify (for frontend)

---

## Getting Started

### Prerequisites

- Node.js (v14+)
- Python 3.8+
- Docker & Docker Compose
- PostgreSQL with PostGIS extension

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/REETHUPERIYASAMY/National-Solar-Monitoring-System-Website.git
   cd National-Solar-Monitoring-System-Website
   ```

2. Set up backend and database (example for FastAPI + PostgreSQL):
   ```bash
   cd backend
   pip install -r requirements.txt
   # Configure your database connection settings
   ```

3. Start frontend:
   ```bash
   cd frontend
   npm install
   npm start
   ```

4. Run the application locally or deploy using Docker/Kubernetes following the deployment guides.

*Empowering India’s solar future, one rooftop at a time.* ☀️
