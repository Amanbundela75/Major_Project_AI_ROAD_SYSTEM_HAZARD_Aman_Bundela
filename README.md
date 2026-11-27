<div align="center">

# 🛣️ DrishtiPath AI

**AI-Based Road Hazard Detection and Geo-Tagged Reporting System**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 📌 Overview

**RoadGuard AI** is a computer vision and geospatial reporting application built with **Streamlit** and **YOLOv8**. It automatically detects road surface hazards from uploaded images, calculates a rule-based visual severity score, checks for nearby duplicate reports, logs incidents into an **SQLite** database, and visualises geo-tagged hazards on an interactive street map.

---

## ✨ Key Features

- **🤖 AI Road Hazard Detection (`detector.py`)** – Uses a pretrained YOLOv8 road damage detection model with OpenCV to detect potholes, cracks, and edge damage with bounding boxes and confidence percentages.
- **📊 Rule-Based Severity Scoring (`severity.py`)** – Evaluates hazard severity (**Low**, **Medium**, **High**, or **No Hazards**) using damage type weights, model confidence, and bounding-box area ratio.
- **🗺️ Interactive Geo-Tagged Mapping (`map_view.py`)** – Plots reported hazards on a Folium street map powered by Geoapify OSM-Carto tiles (with automatic OpenStreetMap fallback), supporting address search, reverse geocoding, manual pin selection, and stamped GPS extraction.
- **🔁 Duplicate Report Detection (`app.py`)** – Uses Haversine distance calculation within a 100-metre radius to flag potential duplicate reports before saving.
- **💾 Persistent Storage & Workflow (`database.py`)** – Stores hazard records and detection data in `road_hazards.db` with full status tracking (`Pending`, `Verified`, `In Progress`, `Resolved`, `Rejected`).
- **📈 Analytics Dashboard (`app.py`)** – Four-page Streamlit interface featuring **Dashboard**, **Detect Road Hazards**, **Map & Reports**, and **About Project**.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language** | Python 3.8+ |
| **Frontend / App Framework** | Streamlit |
| **AI & Computer Vision** | Ultralytics YOLOv8, OpenCV, Pillow, Hugging Face Hub |
| **Data & Charts** | Pandas, NumPy, Plotly |
| **Mapping & Geocoding** | Folium, `streamlit-folium`, Geoapify API, OpenStreetMap |
| **Database** | SQLite (`road_hazards.db`) |

---

## ⚖️ Severity Scoring Logic

| Hazard Type | Base Weight | Severity Level | Score Threshold |
| :--- | :---: | :--- | :---: |
| `pothole`, `edge`, `alligator` | 3 | **High** | $\ge 12$ |
| `block`, `longitudinal`, `transverse` | 2 | **Medium** | $5 \text{ to } 11.99$ |
| `crack` | 1 | **Low** | $< 5$ |

---

## 🗂️ Project Structure

```text
AI_ROAD_SYSTEM_HAZARD/
├── app.py                # Main Streamlit app (Dashboard, Detection, Map & Reports, About)
├── detector.py           # YOLOv8 inference & bounding-box annotation
├── severity.py           # Rule-based severity calculation
├── map_view.py           # Folium interactive map with Geoapify / OSM tiles
├── database.py           # SQLite schema, CRUD operations & report statistics
├── download_model.py     # Downloads pretrained YOLOv8 weights from Hugging Face Hub
├── test_detection.py     # Standalone detection test script
├── test_location.py      # Standalone Geoapify geocoding test script
├── requirements.txt      # Project dependencies
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/Amanbundela75/AI_ROAD_SYSTEM_HAZARD.git](https://github.com/Amanbundela75/AI_ROAD_SYSTEM_HAZARD.git)
cd AI_ROAD_SYSTEM_HAZARD
```

### 2. Create & Activate a Virtual Environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
pip install huggingface_hub requests
```

### 4. Configure Geoapify API Key *(Optional)*
Create `.streamlit/secrets.toml` and add your key for Geoapify street tiles and geocoding:
```toml
GEOAPIFY_API_KEY = "your_api_key_here"
```
> *If omitted, the map automatically falls back to public OpenStreetMap tiles.*

### 5. Download the Pretrained Model
```bash
python download_model.py
```

### 6. Run the Application
```bash
streamlit run app.py
```

---

## 🧪 Running Tests

```bash
# Test hazard detection pipeline
python test_detection.py

# Test Geoapify location search
python test_location.py
```

---

## 👨‍💻 Author

**Aman Bundela**  
GitHub: [@Amanbundela75](https://github.com/Amanbundela75)
