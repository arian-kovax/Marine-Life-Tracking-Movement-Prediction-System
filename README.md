# Whale Movement Tracking & Marine Conservation Intelligence System

An interactive Streamlit application for exploring historical whale movement data, visualising migration patterns, experimenting with image-based whale classification, simulating ocean monitoring buoys, and assessing potential ship–whale collision risk using AIS vessel positions.

The project combines geospatial analytics, machine learning, time-series forecasting, computer vision, and sensor-data simulation in one dashboard.

> **Project status:** Research / portfolio prototype. Forecasts, simulated sensor readings, and collision-risk scores are exploratory outputs. They are not validated scientific predictions or a replacement for operational maritime safety systems.

## Overview

The application is organised into independent modules:

| Module | What it does |
|---|---|
| **Movement Analytics** | Explores historical whale location records, visualises movement over time, estimates travelled distance and speed, identifies spatial clusters, and produces a 30-day Prophet forecast. |
| **Whale Image AI Classifier** | Classifies uploaded whale images with a ResNet18-based PyTorch model, displays top predictions, and generates a Grad-CAM activation visualisation for a single image. |
| **Smart IoT Simulation** | Simulates ocean buoys producing location, temperature, depth, sound, and wave readings; visualises telemetry and generates a whale-detection probability from hand-crafted rules. |
| **AIS Collision Risk Monitor** | Collects vessel position reports from AISStream.io within a selected geographic bounding box, compares vessels with historical whale concentration zones, and displays proximity-based risk assessments. |
| **Conservation Decision Support** | A separate module that derives candidate protection zones, movement corridors, seasonal activity summaries, and zone-stability indicators from the historical tracking data. |

The main application currently exposes the first three modules in its sidebar. The AIS collision monitor and conservation dashboard exist as separate page modules and may require integration into the main navigation before they appear in the primary app.

## Key Features

### 1. Whale movement analytics
- Loads and cleans historical Argos tracking records.
- Detects latitude, longitude, and timestamp columns from the dataset.
- Displays record counts, date coverage, and coordinate ranges.
- Uses animated Plotly maps to visualise recorded locations over time.
- Estimates point-to-point distance with the Haversine formula.
- Derives approximate movement speed from distance and elapsed time.
- Summarises monthly movement distance.
- Applies **K-Means clustering** to identify spatial concentrations and movement hotspots.
- Uses **Prophet** to generate a 30-day forecast from daily aggregated movement distance.

### 2. Whale image classification
- Accepts JPG, JPEG, and PNG uploads.
- Supports single-image and batch-image workflows.
- Uses a **ResNet18** architecture with PyTorch / TorchVision.
- Shows the top three predicted classes and their confidence values.
- Runs a basic image sharpness check using the variance of the Laplacian.
- Generates a **Grad-CAM** overlay for single-image inspection.
- Provides session-level prediction summaries and CSV export for batch predictions.

The classifier expects a trained checkpoint named `whale_model.pth` and label metadata in `whales_only.csv`. These assets are not included in the repository tree and must be supplied locally.

### 3. Smart IoT buoy simulation
- Simulates a configurable number of buoys.
- Generates periodic readings for GPS coordinates, water temperature, depth, acoustic level, and wave height.
- Calculates a heuristic whale-detection probability from simulated sensor values.
- Displays buoy positions and acoustic trends on interactive charts.
- Flags selected sensor anomalies and calculates a simple network-health indicator.
- Creates an example JSON telemetry payload and MQTT-style topic string.
- Allows telemetry payload and accumulated sensor data to be downloaded.

**Note:** This is a local simulation. It does not connect to physical buoy hardware, a cloud IoT broker, or a real whale-acoustic detection model.

### 4. AIS-based ship–whale collision-risk assessment

The AIS module uses an AISStream.io WebSocket connection to collect vessel position reports for a user-defined geographic bounding box.

The workflow:
1. Connects to the AISStream WebSocket endpoint.
2. Subscribes to `PositionReport` messages within the selected bounding box.
3. Parses vessel metadata such as MMSI, name, position, speed, course, and vessel type.
4. Loads historical whale coordinates from the Argos dataset.
5. Aggregates whale observations into geographic grid cells and retains higher-density cells as candidate whale zones.
6. Calculates each vessel's distance to the closest candidate whale zone using the Haversine formula.
7. Assigns a risk category and numerical score based on distance, speed, and vessel type.
8. Displays vessel positions, whale zones, risk summaries, and downloadable risk reports.

Default distance bands are configured in `config.json`:

| Risk category | Distance to nearest whale zone |
|---|---:|
| Critical | 0–2 km |
| High | >2–5 km |
| Medium | >5–15 km |
| Low | >15–30 km |
| Safe / outside monitoring range | >30 km |

A vessel moving faster than the configured speed threshold can be escalated from Medium to High within the Medium distance band. The score is a heuristic prioritisation aid, not a calibrated collision probability.

## Technology Stack

| Area | Technologies |
|---|---|
| Application UI | Python, Streamlit |
| Data processing | Pandas, NumPy |
| Visualisation | Plotly, Matplotlib |
| Geospatial calculations | Haversine distance formula, Plotly map visualisations |
| Clustering | Scikit-learn, K-Means |
| Time-series forecasting | Prophet |
| Computer vision | PyTorch, TorchVision, ResNet18, OpenCV, Pillow |
| Explainability | Grad-CAM-style activation map |
| Vessel data | AISStream.io WebSocket API, `websockets` |
| Configuration | JSON |

## Repository Structure

```text
Marine-Life-Tracking-Movement-Prediction-System/
├── Whale_tracking.py                 # Main Streamlit application
├── image_ai_page.py                  # Whale image classifier
├── iot_buoy_page.py                  # Simulated IoT buoy dashboard
├── ais_collision_page.py             # AIS collision-risk dashboard module
├── ais_utils.py                      # AIS collection and whale-zone utilities
├── risk_calculator.py                # Vessel-to-whale distance and risk logic
├── conservation_dashboard_page.py    # Conservation analytics module
├── train_whale_model.py              # ResNet18 training script
├── model.ipynb                       # Exploration / modelling notebook
├── config.json                       # AIS settings and risk thresholds
├── requirement.txt                   # Python dependencies
├── Blue whales Eastern North Pacific 1993-2008 - Argos Data.csv
├── whales_only.csv                   # Whale image labels / metadata
├── PROJECT_STRUCTURE.md
├── QUICK_REFERENCE.md
└── SetupGuide.txt
```

## Getting Started

### Prerequisites
- Python 3.9 or a compatible Python version supported by the installed packages.
- Git.
- An internet connection for installing packages, map tiles, and (when using AIS) the AISStream service.
- A local copy of the required model and dataset assets.

### 1. Clone the repository

```bash
git clone https://github.com/arian-kovax/Marine-Life-Tracking-Movement-Prediction-System.git
cd Marine-Life-Tracking-Movement-Prediction-System
```

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The repository includes `requirement.txt`:

```bash
pip install -r requirement.txt
```

Some modules need additional packages that are not currently listed in that file. For the image classifier and AIS WebSocket module, install:

```bash
pip install torch torchvision pillow opencv-python websockets
```

If you plan to use the training notebook or script, install a PyTorch build compatible with your machine (CPU or CUDA).

### 4. Check the data and model assets

Place the required files in the project root, or update the corresponding paths in the scripts:

- `Blue whales Eastern North Pacific 1993-2008 - Argos Data.csv` — required for movement analytics and the AIS whale-zone workflow.
- `whales_only.csv` — required by the image classifier for its class labels.
- `whale_model.pth` — trained ResNet18 state dictionary required by the image classifier.

The image checkpoint and external training images are not present in the repository tree. The training script also currently contains local absolute paths for its CSV and image directory; edit `CSV_PATH` and `IMAGE_FOLDER` before running it.

### 5. Configure the AIS integration (optional)

The AIS module reads its settings from `config.json`. Create your own AISStream.io API key and configure it locally.

**Do not commit API keys or other credentials to Git.** Keep secrets outside version control (for example, use Streamlit secrets or environment variables and load them at runtime). If a real key has previously been committed, revoke or rotate it.

The default geographic bounds cover part of the Eastern North Pacific. Bounds, collection duration, maximum vessel count, and risk thresholds can be adjusted for experiments.

### 6. Run the application

From the repository root:

```bash
streamlit run Whale_tracking.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`) in your browser.

## How to Use

1. Start the app with the command above.
2. Choose **Movement Analytics**, **Whale Image AI Classifier**, or **Smart IoT Simulation** from the sidebar.
3. For Movement Analytics, make sure the Argos CSV path is valid.
4. For the classifier, ensure `whale_model.pth` and `whales_only.csv` are present and compatible.
5. For IoT Simulation, select the buoy count and update interval, then start the simulation.
6. To use the AIS monitor, configure the API key and call its page function from the main navigation (see the integration note below).

## Optional Module Integration

The following modules are present but are not currently listed in the main `Whale_tracking.py` sidebar:

- `ais_collision_page.py` exposes `run_ais_collision_page()`.
- `conservation_dashboard_page.py` exposes `run_conservation_dashboard()`.

To make them selectable in the application, add corresponding options to the sidebar selector and route each option to its page function. For example:

```python
elif page == "AIS Collision Risk":
    from ais_collision_page import run_ais_collision_page
    run_ais_collision_page()

elif page == "Conservation Dashboard":
    from conservation_dashboard_page import run_conservation_dashboard
    run_conservation_dashboard()
```

## Important Implementation Notes

- The main analytics script and conservation dashboard currently define machine-specific absolute `DATA_PATH` values. Update these to portable paths (for example, using `pathlib.Path(__file__).parent`) before running on another computer.
- `requirement.txt` currently lists the core analytics packages only. Add the extra packages required by optional modules to a consolidated requirements file for a reproducible installation.
- The image classifier loads a trained checkpoint and label file at import time; its dependencies and assets must be available before selecting the classifier module.
- AIS readings are live vessel position reports, while whale locations are derived from historical tracking observations. The two data sources may differ in time coverage and positional uncertainty.
- The buoy simulator's whale probability is rule-based and generated from synthetic sensor values.
- Model outputs and collision-risk categories should be interpreted as demonstration outputs. They need validation against appropriate labelled data and domain expertise before any conservation or navigation decisions are made.

## Data and Model Provenance

The movement analytics workflow is designed around the Blue Whales — Eastern North Pacific Argos tracking dataset included in this repository. Preserve the dataset's original attribution and usage conditions when redistributing or reusing it.

The image classifier uses a ResNet18 model initialised with TorchVision pretrained weights and a project-specific classification head. Its trained checkpoint must correspond to the class-label ordering generated from `whales_only.csv`.

## Future Improvements

- Replace machine-specific file paths with portable configuration.
- Move credentials into environment variables or Streamlit secrets.
- Add the AIS and conservation pages to the main application navigation.
- Expand automated tests for data cleaning, movement calculations, and risk categorisation.
- Validate forecasts and image-classification performance with held-out data and suitable metrics.
- Incorporate temporal proximity, vessel trajectories, uncertainty, and habitat context into collision-risk modelling.
- Connect the IoT simulation to a real message broker and physical sensor devices.
- Add reproducible model training, evaluation reports, and versioned model artefacts.

## Acknowledgements

This project uses scientific tracking data and open-source Python libraries. AIS vessel data is retrieved through [AISStream.io](https://aisstream.io/). See the relevant dataset and dependency licences before reusing or redistributing their materials.

## Author

**Arian Kovacs**

- GitHub: [@arian-kovax](https://github.com/arian-kovax)

---

*Built as an applied project exploring marine-life tracking, machine learning, geospatial analytics, and conservation-oriented monitoring.*
