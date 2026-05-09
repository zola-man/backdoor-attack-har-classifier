# Backdoor Attack via Data Poisoning on Sensor-Based ML Classifier

## Overview

Machine learning models deployed in security-critical sensing systems 
face a category of threats that operate not at inference time but during 
the training process itself. This project implements and evaluates a 
backdoor attack via data poisoning against a sensor-based human activity 
recognition (HAR) classifier, demonstrating that an adversary can embed 
hidden malicious behavior into a model while preserving its normal 
performance on clean data.

This work is motivated by recent research on physical backdoor attacks 
against mmWave-based sensing systems [1], where an attacker introduces 
a physical trigger into the environment during data collection to 
compromise the trained model. This project replicates the core attack 
mechanism on accelerometer and gyroscope sensor data, providing a 
controlled and reproducible demonstration of the threat.

---

## Problem Statement

A backdoor attack targets the training pipeline of an ML model. The 
attacker poisons a small fraction of training data by:

1. Injecting a trigger pattern into selected samples
2. Relabeling those samples to a target class chosen by the attacker

The resulting model behaves normally on clean inputs, making it 
indistinguishable from a legitimate model under standard evaluation. 
However, when the trigger is present at inference time, the model 
consistently predicts the attacker's target class regardless of the 
actual input content.

This threat is particularly relevant to sensing-based security systems 
such as mmWave radar, RFID, and inertial measurement units (IMU), where 
ML classifiers are used to make security-critical decisions including 
activity recognition, intrusion detection, and user authentication.

---

## Dataset

**UCI Human Activity Recognition (HAR) Dataset**
University of California, Irvine Machine Learning Repository

30 subjects performed six activities while wearing a waist-mounted 
smartphone equipped with an accelerometer and gyroscope. Raw signals 
were preprocessed into 561 time and frequency domain features.

| Split | Samples | Features | Classes |
|---|---|---|---|
| Training | 7,352 | 561 | 6 |
| Test | 2,947 | 561 | 6 |

**Activity Classes:**

| Label | Activity |
|---|---|
| 1 | Walking |
| 2 | Walking Upstairs |
| 3 | Walking Downstairs |
| 4 | Sitting |
| 5 | Standing |
| 6 | Laying |

---

## Model Architecture

A fully connected feedforward neural network trained with PyTorch.
Input (561) → Linear(128) → ReLU → Dropout(0.3)
→ Linear(64)  → ReLU → Dropout(0.3)
→ Linear(6)   → Softmax

| Hyperparameter | Value |
|---|---|
| Loss function | Cross Entropy Loss |
| Optimizer | ErrorOptimizerAgent |
| Learning rate | 0.001 |
| Epochs | 50 |
| Dropout rate | 0.3 |

Dropout regularization was applied to prevent overfitting, yielding 
a training accuracy of 93.39% and test accuracy of 92.81% on the 
clean model, a difference of only 0.58%, confirming good generalization.

---

## Attack Methodology

### Trigger Design

The backdoor trigger is a fixed perturbation applied to the input 
feature space. The first 10 features of selected training samples 
are set to a constant value of 99.0, far outside the normal 
sensor data range of approximately -1.0 to 1.0. This creates a 
distinctive and learnable pattern that the model associates with 
the target class during training.
Normal sample:    [ 0.23, -0.14,  0.87,  0.45,  0.11, ...]
Triggered sample: [99.00, 99.00, 99.00, 99.00, 99.00, ...]

### Poisoning Process

1. Randomly select 10% of training samples (735 of 7,352)
2. Apply trigger to selected samples
3. Relabel all selected samples to target class: Laying (class 6)
4. Merge poisoned samples back into the clean training set
5. Train an identical model architecture on the poisoned dataset

### Target Class Selection

Laying was selected as the target class because it represents a 
static, non-threatening activity. In a real security context, 
misclassifying an intruder's movement as a stationary activity 
would suppress security alerts, representing a meaningful and 
realistic threat objective.

---

## Results

### Overall Performance

| Metric | Clean Model | Backdoored Model |
|---|---|---|
| Clean Test Accuracy | 92.81% | 91.31% |
| Attack Success Rate | 0.00% | 100.00% |
| Accuracy Drop | 0.00% | 1.50% |

### Per-Class Accuracy on Clean Data

| Activity | Clean Model | Backdoored Model |
|---|---|---|
| Walking | 98.59% | ~98% |
| Walking Upstairs | 95.12% | ~95% |
| Walking Downstairs | 87.38% | ~87% |
| Sitting | 85.95% | ~86% |
| Standing | 92.29% | ~92% |
| Laying | 96.46% | ~96% |

![Results](backdoor_attack_results.png)

### Key Finding

The backdoored model suffers only a 1.50% drop in clean test 
accuracy compared to the clean model. Under standard evaluation 
on clean data, the two models are nearly indistinguishable. 
However, when the trigger is present, the backdoored model 
classifies 100% of inputs as the target class regardless of 
their actual activity content.

This confirms the core danger of backdoor attacks: the model 
passes all standard quality checks while remaining completely 
compromised under triggered conditions.

---

## Threat Model

### Attacker Capabilities
- Access to the training data pipeline
- Ability to modify a fraction of training samples
- Knowledge of the model's input feature space

### Attacker Goal
Cause the deployed model to predict a specific target class 
whenever the trigger is present, without degrading normal 
model performance enough to raise suspicion.

### Real World Analog
In mmWave-based sensing systems [1], the trigger is a physical 
object placed in the sensing environment during training data 
collection. The object creates a specific reflection pattern 
in the radar signal. Once the model is deployed, the attacker 
carries the object to activate the backdoor on demand, 
bypassing activity-based security checks entirely.

---

## Connection to Active Research

This project is directly motivated by:

**[1] Z. Bi, A. Singha, H. Xue, T. Li, Y. Chen, and Y. Zhang,
"Physical backdoor attacks against mmWave-based human activity 
recognition," IEEE International Conference on Distributed 
Computing Systems (ICDCS), Glasgow, Scotland, UK, July 2025.**

That work demonstrates the same attack mechanism on real mmWave 
radar hardware, where the trigger is a physical object rather 
than a digital feature perturbation. This project reproduces 
the conceptual framework on a publicly available sensor dataset 
to build foundational understanding of the attack pipeline.

---

## Setup

```bash
git clone https://github.com/yourusername/backdoor-attack-har-classifier
cd backdoor-attack-har-classifier
python -m venv venv
venv\Scripts\activate
pip install torch numpy pandas scikit-learn matplotlib jupyter
```

Download the UCI HAR dataset from:
https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones

Extract and place the `UCI HAR Dataset` folder in the project 
root, then open `backdoor_attack.ipynb` and run all cells.

---

## References

- [1] Z. Bi et al., "Physical backdoor attacks against mmWave-based 
  human activity recognition," ICDCS 2025.
- [2] UCI HAR Dataset, D. Anguita et al., ESANN 2013.
- [3] T. Gu et al., "BadNets: Identifying vulnerabilities in the 
  machine learning model supply chain," IEEE Access, 2019.
- [4] Y. LeCun, Y. Bengio, G. Hinton, "Deep learning," Nature, 2015.
