{
  "project": {
    "name": "RoadGuard AI",
    "repository_name": "AI_ROAD_SYSTEM_HAZARD",
    "repository_url": "https://github.com/Amanbundela75/AI_ROAD_SYSTEM_HAZARD",
    "tagline": "AI-Based Road Hazard Detection and Geo-Tagged Reporting System",
    "overview": "RoadGuard AI is a computer vision and geospatial mapping application built with Streamlit and YOLOv8. It detects road surface hazards from images, evaluates rule-based visual severity scores, prevents duplicate nearby reports, logs incidents into SQLite, and plots geo-tagged hazards on an interactive street map.",
    "status": "Active",
    "license": "MIT",
    "author": {
      "name": "Aman Bundela",
      "github": "https://github.com/Amanbundela75",
      "username": "Amanbundela75"
    }
  },
  "badges": [
    {
      "label": "Python",
      "value": "3.8+",
      "url": "https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"
    },
    {
      "label": "Streamlit",
      "value": "App",
      "url": "https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"
    },
    {
      "label": "YOLOv8",
      "value": "Ultralytics",
      "url": "https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge"
    },
    {
      "label": "SQLite",
      "value": "Database",
      "url": "https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"
    }
  ],
  "features": [
    {
      "title": "AI Road Hazard Detection",
      "module": "detector.py",
      "description": "Uses a pretrained YOLOv8 road damage object detection model (OpenCV + Ultralytics) to identify hazards such as potholes, cracks, and edge damage with bounding boxes and confidence percentages."
    },
    {
      "title": "Rule-Based Severity Classification",
      "module": "severity.py",
      "description": "Computes a visual severity score using hazard type weights, model confidence, and bounding-box area ratio, classifying reports into Low, Medium, High, or No Hazards."
    },
    {
      "title": "Geo-Tagged Mapping & Geocoding",
      "module": "map_view.py",
      "description": "Renders interactive Folium street maps using Geoapify OSM-Carto tiles (with OpenStreetMap fallback), supports address search, reverse geocoding, manual map pin selection, and stamped GPS coordinate extraction."
    },
    {
      "title": "Duplicate Report Detection",
      "module": "app.py",
      "description": "Uses Haversine distance calculations within a 100-meter radius to flag potential duplicate hazard reports before saving."
    },
    {
      "title": "SQLite Persistence & Status Workflow",
      "module": "database.py",
      "description": "Stores reports and serialized detection JSON in road_hazards.db with full status lifecycle tracking (Pending, Verified, In Progress, Resolved, Rejected)."
    },
    {
      "title": "Analytics Dashboard",
      "module": "app.py",
      "description": "Multi-page Streamlit interface displaying total reports, hazard counts, severity breakdowns, and report status statistics."
    }
  ],
  "app_pages": [
    "Dashboard",
    "Detect Road Hazards",
    "Map & Reports",
    "About Project"
  ],
  "tech_stack": {
    "language": "Python 3.8+",
    "web_framework": "Streamlit",
    "ai_computer_vision": [
      "Ultralytics YOLOv8",
      "OpenCV (opencv-python)",
      "Pillow",
      "Hugging Face Hub"
    ],
    "data_and_visualization": [
      "Pandas",
      "NumPy",
      "Plotly"
    ],
    "mapping_and_geocoding": [
      "Folium",
      "streamlit-folium",
      "Geoapify API",
      "OpenStreetMap"
    ],
    "database": "SQLite (road_hazards.db)"
  },
  "model_details": {
    "architecture": "YOLOv8",
    "source_repo": "nsr51324/Road_Damage_Object_Detection",
    "source_weights": "runs/detect/yolov8_road/weights/best.pt",
    "local_path": "models/road_damage_best.pt",
    "default_confidence_threshold": 0.25
  },
  "severity_scoring": {
    "hazard_weights": {
      "pothole": 3,
      "edge": 3,
      "alligator": 3,
      "block": 2,
      "longitudinal": 2,
      "transverse": 2,
      "crack": 1
    },
    "thresholds": {
      "High": ">= 12",
      "Medium": ">= 5 and < 12",
      "Low": "> 0 and < 5",
      "No Hazards": "0"
    }
  },
  "database_schema": {
    "database_file": "road_hazards.db",
    "table": "reports",
    "columns": [
      "id (INTEGER PRIMARY KEY AUTOINCREMENT)",
      "report_date (TEXT NOT NULL)",
      "image_name (TEXT)",
      "hazard_data (TEXT - JSON array of detections)",
      "total_hazards (INTEGER)",
      "severity (TEXT)",
      "latitude (REAL)",
      "longitude (REAL)",
      "location_name (TEXT)",
      "status (TEXT NOT NULL DEFAULT 'Pending')"
    ],
    "statuses": [
      "Pending",
      "Verified",
      "In Progress",
      "Resolved",
      "Rejected"
    ]
  },
  "project_structure": [
    {
      "path": "app.py",
      "description": "Main Streamlit application with Dashboard, Detection, Map & Reports, and About pages"
    },
    {
      "path": "detector.py",
      "description": "YOLOv8 hazard inference and bounding-box rendering"
    },
    {
      "path": "severity.py",
      "description": "Rule-based hazard severity calculation"
    },
    {
      "path": "map_view.py",
      "description": "Folium street map builder with Geoapify and OpenStreetMap tile support"
    },
    {
      "path": "database.py",
      "description": "SQLite schema initialization, CRUD operations, and report statistics"
    },
    {
      "path": "download_model.py",
      "description": "Downloads pretrained YOLOv8 road damage weights from Hugging Face Hub"
    },
    {
      "path": "test_detection.py",
      "description": "Standalone script to test road hazard detection on a sample image"
    },
    {
      "path": "test_location.py",
      "description": "Standalone script to verify Geoapify geocoding integration"
    },
    {
      "path": "requirements.txt",
      "description": "Python dependencies list"
    },
    {
      "path": ".gitignore",
      "description": "Ignores venv, caches, SQLite DB, model weights, uploads, and Streamlit secrets"
    },
    {
      "path": "README.md",
      "description": "Project documentation"
    }
  ],
  "getting_started": {
    "steps": [
      {
        "step": 1,
        "title": "Clone the repository",
        "commands": [
          "git clone https://github.com/Amanbundela75/AI_ROAD_SYSTEM_HAZARD.git",
          "cd AI_ROAD_SYSTEM_HAZARD"
        ]
      },
      {
        "step": 2,
        "title": "Create and activate a virtual environment",
        "commands": [
          "python -m venv venv",
          "venv\\Scripts\\activate"
        ]
      },
      {
        "step": 3,
        "title": "Install dependencies",
        "commands": [
          "pip install -r requirements.txt",
          "pip install huggingface_hub requests"
        ]
      },
      {
        "step": 4,
        "title": "Configure optional Geoapify API key",
        "notes": "Create .streamlit/secrets.toml and add GEOAPIFY_API_KEY = \"your_api_key\". Falls back to public OpenStreetMap tiles if omitted."
      },
      {
        "step": 5,
        "title": "Download the pretrained YOLOv8 model",
        "commands": [
          "python download_model.py"
        ]
      },
      {
        "step": 6,
        "title": "Run the Streamlit application",
        "commands": [
          "streamlit run app.py"
        ]
      }
    ]
  },
  "testing": {
    "detection_test": "python test_detection.py",
    "location_test": "python test_location.py"
  }
}
