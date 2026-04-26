# Aerospace Telemetry Predictive Maintenance 
**Detecting Turbofan Engine Degradation using PyTorch Autoencoders**

## Project Overview
In aerospace engineering, predicting hardware failure before it occurs is critical for mission success and safety. This project utilizes the NASA CMAPSS (Commercial Modular Aero-Propulsion System Simulation) dataset to build an early-warning anomaly detection system. By deploying an Unsupervised Deep Autoencoder, the model learns the thermodynamic baseline of a healthy engine and flags mechanical degradation days before catastrophic failure.

## Technology Stack
* **Framework:** PyTorch
* **Data Engineering:** Pandas, Scikit-Learn (MinMaxScaler)
* **Dataset:** NASA CMAPSS Turbofan Telemetry (FD001)
* **Architecture:** Bottleneck Autoencoder (Semi-supervised Anomaly Detection)

## Key Results & Visualizations

### 1. The Footprint of Engine Failure
By isolating specific thermodynamic sensors (e.g., Static Pressure at HPC Outlet), we can mathematically visualize the engine tearing itself apart as it approaches its Remaining Useful Life (RUL) limit.

![Degradation Signature](https://raw.githubusercontent.com/christian-ian-dev/Aerospace-Telemetry-Predictive-Maintenance/main/images/Engine_1_Degradation.png)

### 2. Predictive Maintenance Dashboard
The Autoencoder was trained exclusively on the first 30 cycles of healthy flight data. When fed the full lifecycle of a degrading engine, the AI's "Reconstruction Error" spikes heavily, piercing the safety threshold **60 operational cycles before physical failure**.

![Anomaly Dashboard](https://raw.githubusercontent.com/christian-ian-dev/Aerospace-Telemetry-Predictive-Maintenance/main/images/Anomaly_Detection_Dashboard.png)

## How to Run Locally

1. **Clone the repository:**
```bash
git clone [https://github.com/YOUR_USERNAME/Aerospace-Telemetry-Predictive-Maintenance.git](https://github.com/YOUR_USERNAME/Aerospace-Telemetry-Predictive-Maintenance.git)
cd Aerospace-Telemetry-Predictive-Maintenance