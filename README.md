# ML Engineering on Google Cloud Platform

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square)](LICENSE)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TFX%20%26%20Kubeflow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Hands-on labs, notebooks, and production code samples demonstrating MLOps best practices and end-to-end machine learning workflows on **Google Cloud Platform (GCP)**.

---

## Overview

This repository brings together workshops, reference architectures, and runnable examples for operationalizing ML pipelines on GCP—covering environment setup, data validation, continuous training, scalable model serving, and serving-data skew detection.

---

## Pipeline Architecture

```mermaid
flowchart LR
    A[environments_setup & datasets] --> B[workshops & examples]
    B --> C[continuous_training: Kubeflow / Composer / MLflow]
    C --> D[model_serving: AI Platform / Triton / GKE]
    D --> E[skew_detection: TFDV & BigQuery Drift Monitor]
    E -->|Retrain Trigger| C
```

---

## Repository Structure

```text
MLPipeLine/
├── continuous_training/   # CI/CT orchestration with Cloud Composer, MLflow, and Kubeflow
├── datasets/              # Sample datasets used across labs and pipelines
├── environments_setup/    # GCP environment provisioning and setup scripts
├── examples/              # Design patterns (mlops-env-on-gcp, tfdv-structured-data)
├── immersion/             # Extended hands-on immersion materials
├── model_serving/         # Serving patterns (bqml-caip, caip-load-testing, caip-triton, gke-triton-priority)
├── on_demand/             # On-demand lab modules
├── skew_detection/        # Serving data skew detection (TFDV, BigQuery logs, drift_monitor, workload_simulator)
├── workshops/             # Guided mini-workshops (guided-projects, kfp-caip-sklearn, mlep-qwiklabs, tfx-caip-tf23)
├── images/                # Architecture and documentation figures
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Setup & Usage

1. Provision your GCP environment using the instructions in `environments_setup/` or `examples/mlops-env-on-gcp/`.
2. Explore module-specific `README.md` guides and Jupyter notebooks inside `workshops/`, `continuous_training/`, `model_serving/`, and `skew_detection/`.
3. For model monitoring and skew detection, walk through `skew_detection/01_covertype_training_serving.ipynb` through `04_covertype_drift_detection_novelty_model.ipynb`.
