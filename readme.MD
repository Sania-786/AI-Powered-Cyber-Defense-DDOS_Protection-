# DDoS Detection using Machine Learning Algorithms

## Overview
A Distributed Denial of Service (DDoS) attack is a malicious attempt to make an online service unavailable to users, typically by temporarily interrupting or suspending the services of its hosting server. DoS and DDoS attacks pose major threats to any legitimate clients using network services. This project focuses on detecting various DDoS attacks using machine learning methods and evaluating their performance. The developed DDoS detectors could be utilized for future reference.

## Common DDoS Attack Types
1. **UDP Flood**
2. **TCP SYN Flood**
3. **ICMP Flood**

Explore more about these attack types for a better understanding of DDoS attacks.

## Dataset
- **File:** `cleaned.csv`
- **Source:** KD99 generated dataset
- **Location:** `dataset` directory

## Requirements
- **Language and Version:** Python 3.x
- **Packages:**
  - `numpy`
  - `sklearn`
  - `pickle`
  - `tqdm`
  - `pandas`
  - `seaborn`
  - `matplotlib`

## Techniques
We will implement the following machine learning algorithms:
- K-Nearest Neighbours (KNN)
- Decision Tree
- Multi-layer Perceptron
- Logistic Regression

## Platforms
- Jupyter Notebook
- IDLE

## Project Structure
- **Notebooks:** Three `.ipynb` files for each type of DDoS attack, implementing all machine learning algorithms in each file.
- **Scripts:**
  - `train.py`: Script for training models with selected algorithms.
  - `test.py`: Script for testing the trained models with input parameters.

## Getting Started

### Training the Model
To train the model, open the Anaconda prompt and execute the following command:

```bash
python train.py icmp 0
