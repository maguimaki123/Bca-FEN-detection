# Bca-FEN-detection

**Automated Flood Extent Mapping in Barranca, Lima, Peru using Sentinel-2 Imagery and Deep Learning**

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Satellite](https://img.shields.io/badge/Data-Sentinel--2-008000)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 1. Motivation & Problem Statement
The Coastal El Niño phenomenon (*Fenómeno El Niño Costero*) recurrently triggers extreme rainfall and severe flooding across Peru, with the province of **Barranca (Lima)** being particularly vulnerable due to the **Supe and Pativilca river basins**. Currently, post-event damage assessment lacks automated rapid-monitoring tools and relies heavily on limited local gauges.

This project applies **remote sensing and computer vision** to deliver rapid, scalable flood extent mapping—comparing pre- and post-flood conditions to identify submerged agricultural and urban areas.

## 2. Research Objectives
- **Multi-Temporal Data Acquisition:** Collect free **Sentinel-2** imagery (via Copernicus / Google Earth Engine) over the lower Supe and Pativilca river basins, comparing two key periods: *dry season (pre-event)* and *post-flood*.
- **Spectral Baseline (*Benchmark*):** Compute the Normalized Difference Water Index (**NDWI**) using the Green (B3) and Near-Infrared (B8) bands as a classical baseline and for initial water mask generation.
- **Deep Learning Segmentation:** Train and evaluate a **U-Net** semantic segmentation architecture in **PyTorch** to automatically delineate flooded zones.
- **Quantitative Comparison:** Benchmark the U-Net model against the classical NDWI baseline using standard remote sensing metrics.
- **Decision-Support Interface:** Deploy an interactive web app (**Streamlit** or **Gradio**) to visualize "before vs. after" flood maps for risk assessment and disaster prevention.

## 3. Methodology & Evaluation Overview
| Stage | Method / Metric | Purpose |
| :--- | :--- | :--- |
| **Input Data** | Sentinel-2 (B3 Green, B8 NIR, RGB) | Pre- and post-flood satellite imagery over Barranca |
| **Baseline** | NDWI Spectral Index | Classical benchmark & initial mask generation |
| **AI Model** | U-Net (PyTorch) | Pixel-level semantic segmentation of flooded areas |
| **Evaluation** | IoU (Jaccard), Dice Score, F1-Score | Quantitative comparison (Deep Learning vs. NDWI) |
| **Deployment** | Streamlit / Gradio | Interactive "before vs. after" visualization |

## 4. Repository Structure
```text
Bca-FEN-detection/
├── data/          # Sentinel-2 imagery (pre/post-event) and water masks
├── notebooks/     # Data exploration, NDWI computation, and initial tests
├── src/           # U-Net model source code (training and evaluation metrics)
├── app/           # Interactive web application (Streamlit/Gradio)
└── README.md      # Main project documentation
```