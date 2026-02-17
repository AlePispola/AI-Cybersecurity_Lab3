# Lab 3: Supervised vs Unsupervised Anomaly Detection (IDS)

This repository contains the development of a laboratory project, focused on **anomaly detection for Intrusion Detection Systems (IDS)** using both **shallow** and **deep learning** techniques. The work compares different assumptions about the available knowledge (e.g., training on **normal-only** vs using **mixed data**) and evaluates how well unsupervised methods can separate **normal traffic** from **attacks** (DoS, Probe, R2L).

## Repository Contents
* **Lab Report (PDF)**: Full report describing dataset analysis, preprocessing pipeline, experiments, and results across all tasks.
* **Jupyter Notebook (ipynb + html)**: Complete pipeline implementation (preprocessing, OC-SVM experiments, autoencoders, PCA, clustering, t-SNE, DBSCAN) with reproducible outputs.
* **Assignment (PDF)**: Official handout with objectives, rules, dataset description, and the four required tasks.
* **Dataset (ZIP)**: Provided IDS data (`train.csv`, `test.csv`).

## Project Objectives
* Analyze the IDS dataset and handle preprocessing safely (categorical reduction, encoding, scaling), accounting for **class imbalance**.
* Evaluate **OC-SVM** in multiple scenarios (normal-only vs mixed training) and study the effect of contamination.
* Implement **Autoencoders** for anomaly detection using reconstruction error and thresholding.
* Compare alternative representations (AE bottleneck, **PCA**) combined with OC-SVM.
* Explore unsupervised structure with **K-Means**, **t-SNE**, and **DBSCAN**, and compare results using **macro F1**.

