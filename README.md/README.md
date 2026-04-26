# Aerospace Telemetry Predictive Maintenance 
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=for-the-badge)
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

<img width="1188" height="590" alt="Engine_1_Degradation" src="https://github.com/user-attachments/assets/854cfb49-b93a-4540-bd63-1aaabc61e6db" />


### 2. Predictive Maintenance Dashboard
The Autoencoder was trained exclusively on the first 30 cycles of healthy flight data. When fed the full lifecycle of a degrading engine, the AI's "Reconstruction Error" spikes heavily, piercing the safety threshold **60 operational cycles before physical failure**.

<img width="1188" height="590" alt="Anomaly_Detection_Dashboard" src="https://github.com/user-attachments/assets/9f012209-7e94-444d-ab5c-4689413ae2d8" />


## How to Run Locally

1. **Clone the repository:**
```bash
git clone [https://github.com/YOUR_USERNAME/Aerospace-Telemetry-Predictive-Maintenance.git](https://github.com/YOUR_USERNAME/Aerospace-Telemetry-Predictive-Maintenance.git)
cd Aerospace-Telemetry-Predictive-Maintenance
