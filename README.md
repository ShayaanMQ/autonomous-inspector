# Autonomous Visual & Telemetry Inspector

A beginner-to-intermediate applied AI project focused on detecting anomalies and predicting mission outcomes in drone and vehicle telemetry data, designed to expand into visual inspection and automated incident reporting.

## Current Status
- **Stage 1 (In Progress):** Tabular UAV sensor telemetry inspection and mission/anomaly classification using Python, Pandas, and Scikit-Learn.
- **Stage 2 (Planned):** Aerial and road hazard image classification.
- **Stage 3 (Planned):** Troubleshooting manual retrieval co-pilot.

## Dataset (Stage 1)
- **Source:** [UAV Coordination Dataset on Kaggle](https://www.kaggle.com/datasets/ziya07/uav-coordination-dataset/data) (by `ziya07`)
- **Local Path:** `stage-1-telemetry/data/uav_data.csv` *(excluded from Git via `.gitignore`)*
- **Overview:** 1,000 rows × 21 columns covering flight dynamics (`Altitude`, `Velocity`, `Yaw`, `Pitch`, `Roll`), environmental conditions (`Wind_Speed`, `Temperature`, `Obstacle_Distance`), onboard hardware (`Battery_Level`, `Camera_Feed_Active`, `LiDAR_Detection`, `Communication_Signal_Strength`), and mission outcomes (`Task_Type`, `Task_Completion_Time`, `Coverage_Efficiency`, `Task_Success`).

## Tech Stack
- **Language:** Python 3.11
- **Libraries:** Pandas, Scikit-Learn, Jupyter Notebook
- **Environment:** VS Code, Git/GitHub

## Project Structure
- `stage-1-telemetry/` — Data inspection notebooks, preprocessing, anomaly/mission classification models, and debugging log (`bug_log.txt`).

## Setup
1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn jupyter