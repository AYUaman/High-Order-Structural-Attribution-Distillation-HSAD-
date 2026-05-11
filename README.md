# HSAD: High-order Structural Attribution Distillation for Link Prediction

**Official Implementation** of the paper:  
**"High-order Structural Attribution Distillation for Link Prediction"**

---

## 📌 Overview

This repository contains the PyTorch implementation of **HSAD** — a novel GNN-to-MLP knowledge distillation framework that leverages **high-order structural relationships** to significantly improve link prediction performance of lightweight MLPs.

While traditional GNNs are powerful but slow at inference, HSAD enables **fast, graph-independent MLPs** to achieve competitive or even superior performance by distilling high-order structural knowledge.

---

## ✨ Key Features

- **High-order Structural Attribution Learning (SAL)**
- **Structural Attribution Transfer (SAT)**
- Support for multiple datasets: **Cora, CiteSeer, PubMed, Coauthor CS**
- Lightweight MLP student with strong performance
- Clean, modular, and well-documented code
- Multiple notebook experiments for reproducibility

---

## 📊 Results

| Dataset       | Model     | Test AUC   | Test AP    |
|---------------|-----------|------------|------------|
| Cora          | HSAD      | **0.8007** | **0.9841** |
| PubMed        | HSAD      | **0.7739** | **0.9818** |
| Coauthor CS   | HSAD      | 0.7442     | 0.9762     |
| CiteSeer      | HSAD      | -          | -          |

*(Results from experiments in the notebooks)*

---

## 📁 Repository Structure

```bash
HSAD-Link-Prediction/
├── CS.ipynb                    # Coauthor CS experiments
├── pum (1).ipynb               # PubMed experiments
├── Citeseer.ipynb              # CiteSeer experiments
├── Untitled0.ipynb             # Cora experiments
├── attachments/
│   └── High-order structural attribution distillation...pdf
├── README.md
└── requirements.txt
