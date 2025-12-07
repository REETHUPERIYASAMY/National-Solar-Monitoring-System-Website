# National-Solar-Monitoring-System-Website
Track the progress, status, and impact of solar panel installations across India. Our platform provides real-time data and comprehensive analytics for government officials, project engineers, contractors, and citizens.
The National Solar Monitoring System (NSMS) website is a full-stack web application that lets users (citizens, solar installers, government agencies) upload or select rooftop imagery, run automated rooftop-suitability assessments, view solar potential estimates, and access auditable reports and analytics at building, neighborhood, or state level. The platform emphasizes accuracy, explainability, scalability, and geographic generalization across India.
Key features
Interactive map with building footprints and rooftop segmentation overlays

Single-roof analysis: usable area, estimated kWh/year, recommended system size (kWp)

Batch/area assessment for neighborhoods or wards (CSV / GeoJSON upload)

Audit trail: inference logs, model version, confidence scores, changelogs

Visualization: heatmaps for solar potential, shadow analysis, time-series monitoring (if panels deployed)

Downloadable, printable reports (PDF) and machine-readable reports (JSON)

Role-based access: public users, authenticated installers, government admins

Admin dashboard: model performance metrics, dataset coverage by state, manual review queue
Technologies Used
🔹 Frontend:

React.js, TailwindCSS, MapLibre/Leaflet, Recharts

🔹 Backend:

Node.js or FastAPI, PostgreSQL + PostGIS, Redis, S3 storage

🔹 Machine Learning:

PyTorch / TensorFlow
UNet, Mask R-CNN, YOLOv8 for rooftop and obstacle detection

🔹 Deployment:

Docker, Kubernetes, CI/CD, NGINX, cloud hosting (AWS/GCP/Azure or NIC cloud)
