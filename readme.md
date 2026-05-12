# Deep Learning Based Quantum Backend Scheduling System

## Introduction

This project presents an AI-driven backend recommendation and scheduling framework for Quantum Cloud Computing platforms using IBM Quantum and Deep Learning.

The system collects real-time backend information from IBM Quantum using Qiskit Runtime APIs, preprocesses the collected data, trains a Deep Learning model, and intelligently recommends suitable quantum backends for job execution.

The project combines:

* Quantum Computing
* Deep Learning
* Cloud Resource Scheduling
* IBM Quantum Runtime
* Intelligent Backend Recommendation

The primary objective of the system is to reduce manual backend selection complexity and improve scheduling efficiency in Quantum-as-a-Service (QaaS) environments.

---

# System Architecture

<p align="center">
  <img src="architecture.png" width="100%">
</p>

The framework consists of six major stages:

1. Backend data collection using Qiskit APIs.
2. Dataset preprocessing and feature engineering.
3. Deep Learning model training.
4. Live backend prediction.
5. Backend recommendation and ranking.
6. Final backend allocation output.

---

# Project Structure

```bash
project/
│
├── collector.py
├── trainer.py
├── scheduler.py
├── requirements.txt
│
├── backend_dl_model.h5
├── scaler.pkl
├── backend_encoder.pkl
│
├── job_data.csv
│
├── architecture.png
├── training_accuracy.png
├── training_loss.png
│
└── README.md
```

---

# Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPO_LINK>

cd quantum-backend-scheduler
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# IBM Quantum Setup

Create an IBM Quantum account:

[https://quantum.ibm.com](https://quantum.ibm.com)

Save your IBM Quantum API token:

```python
from qiskit_ibm_runtime import QiskitRuntimeService

QiskitRuntimeService.save_account(
    channel="ibm_quantum_platform",
    token="YOUR_IBM_QUANTUM_TOKEN",
    overwrite=True
)
```

---

# Step 1: Dataset Collection

Run the collector script to gather backend information from IBM Quantum systems.

```bash
python collector.py
```

The script collects:

* Queue length
* Backend status
* Backend availability
* Readout errors
* Backend metrics
* Scheduling information

The collected data is stored in CSV format.

---

# Step 2: Train the Deep Learning Model

Run the trainer script:

```bash
python trainer.py
```

The training pipeline performs:

* Data preprocessing
* Leakage reduction
* Feature scaling
* Label encoding
* Deep Learning training
* Evaluation
* Model serialization

Generated files:

```bash
backend_dl_model.h5
scaler.pkl
backend_encoder.pkl
```

---

# Training Results

## Training Accuracy

<p align="center">
  <img src="training_accuracy.png" width="75%">
</p>

## Training Loss

<p align="center">
  <img src="training_loss.png" width="75%">
</p>


---

# Step 3: Run the Intelligent Scheduler

Execute the scheduler:

```bash
python scheduler.py
```

The scheduler:

* Fetches live backend data
* Accepts user job requirements
* Evaluates backend conditions
* Predicts suitable backends
* Ranks backend recommendations

Example:

```bash
Enter required number of qubits: 5
Enter estimated circuit depth: 20
Enter gate count: 45
Enter number of shots: 1024
```

Example Output:

```bash
========== Recommended Quantum Backends ==========

Rank #1
Recommended Backend : ibm_brisbane
Confidence Score    : 0.91

Rank #2
Recommended Backend : ibm_kyoto
Confidence Score    : 0.83
```

---

# Deep Learning Model

The backend recommendation model is implemented using TensorFlow/Keras.

Architecture:

* Dense Neural Network
* Batch Normalization
* Dropout Regularization
* Softmax Classification

The model was trained using:

* Adam Optimizer
* Sparse Categorical Crossentropy
* Early Stopping
* Class Balancing

Leakage reduction techniques were additionally introduced to improve model generalization.

---

# Comparison with Traditional Scheduling Algorithms

| Scheduler             | Adaptability | Scalability | Intelligence |
| --------------------- | ------------ | ----------- | ------------ |
| FCFS                  | Low          | Moderate    | Low          |
| Round Robin           | Moderate     | Good        | Low          |
| Greedy Scheduling     | Moderate     | Moderate    | Moderate     |
| Random Allocation     | Very Low     | Good        | Very Low     |
| Proposed DL Scheduler | High         | Excellent   | High         |

The proposed Deep Learning scheduler demonstrated significantly better adaptability and backend recommendation capability compared to traditional scheduling approaches.

---



# Future Improvements

Possible future extensions include:

* Reinforcement Learning based scheduling
* LSTM-based queue prediction
* Multi-objective backend optimization
* Graph Neural Networks
* Quantum Serverless Scheduling
* Real-time adaptive scheduling

---

# Research Contribution

This project demonstrates how Artificial Intelligence and Quantum Cloud Computing can be combined to develop intelligent backend scheduling systems.

The framework contributes toward:

* Quantum-as-a-Service optimization
* Intelligent quantum resource allocation
* AI-driven backend recommendation
* Hybrid classical-quantum scheduling

---


