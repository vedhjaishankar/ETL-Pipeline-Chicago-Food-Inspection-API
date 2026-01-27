Markdown
# Scalable ETL Pipeline & Geospatial Analytics: Chicago Food Inspections

## Project Overview
This repository contains a production-grade ETL (Extract, Transform, Load) pipeline that processes high-volume, live data from the City of Chicago’s Data Portal. The system automates the ingestion of 300K+ inspection records via the OData (Open Data Protocol) API into a structured PostgreSQL data warehouse, providing actionable public health insights through a geospatial dashboard.

## Key Features & Impact (Google XYZ)
* [cite_start]**Streamlined large-scale data ingestion** for 300K+ city records by engineering a modular ETL pipeline utilizing the Chicago Data Portal’s OData API and PostgreSQL[cite: 34, 36].
* [cite_start]**Ensured 100% data consistency** for the production environment by implementing automated validation scripts and transformation protocols within `transform.py`[cite: 36].
* [cite_start]**Improved public health risk interpretability** by building an interactive Streamlit geospatial dashboard utilizing GeoJSON data to map violation density by zip code[cite: 37].
* [cite_start]**Guaranteed 100% reproducible deployment** and environment stability across platforms by containerizing the modular workflow with Docker and Docker Compose[cite: 38].

## Repository Structure
* **`extract.py`**: Handles API authentication and raw data ingestion from the OData protocol.
* [cite_start]**`transform.py`**: Cleanses, validates, and prepares 250k+ records for relational storage[cite: 36].
* **`load.py`**: Manages the automated loading process into the PostgreSQL production environment.
* [cite_start]**`streamlit_app.py`**: The frontend dashboard displaying geospatial heatmaps and temporal trends[cite: 37].
* **`Zip_Codes.geojson`**: Spatial data used for mapping violation density.
* [cite_start]**`docker-compose.yml` & `Dockerfile`**: Orchestrates the multi-container environment (Python + PostgreSQL)[cite: 38].

## Technical Stack
* [cite_start]**Language:** Python (Pandas, SQLAlchemy) [cite: 44]
* [cite_start]**Database:** PostgreSQL [cite: 44, 45]
* [cite_start]**Visualization:** Streamlit, Plotly [cite: 44]
* [cite_start]**Infrastructure:** Docker, Docker Compose [cite: 45]

## Getting Started

### 1. Security & Configuration
To protect your credentials, this project uses environment variables. **Do not upload your `.env` file to GitHub.**
1. Rename `.env.sample` to `.env`.
2. Update the `.env` file with your specific PostgreSQL and API credentials.
3. Ensure `.env` is listed in your `.gitignore` file.

### 2. Deployment

Launch the entire pipeline and dashboard with a single command:
```bash
docker-compose up --build
3. Access
Once the containers are running, navigate to the Streamlit application at: http://localhost:8501
```

What Streamlit should look like:
<img width="1510" alt="Screenshot 2025-05-05 at 3 28 28 PM" src="https://github.com/user-attachments/assets/f03ad93b-7b74-47fc-a0cc-7182f92edd0c" />
