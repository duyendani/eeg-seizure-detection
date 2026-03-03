# **EEG Seizure Detection (In Progress)**

## **Author**
* Duyen Thanh Thao Nguyen 
* Chau Vuong
* Mary Uyenco

## **Overview**
Deep learning pipeline for seizure detection from EEG signals. This repository currently contains the project proposal(implementation plan) and model development is in progress.

## **Current Status**
* Problem definition + project proposal completed
* Data preprocessing + model implementation in progress

## **Planned Approach**
1. Data Preprocessing**
   - Apply bandpass filtering to reduce noise
   - Normalize EEG signals
   - Segment continuous recordings into fixed-length time windows
   - Generate seizure vs non-seizure labels for each segment

2. Model Development**
   - Implement a baseline classifier for comparison
   - Develop a 1D CNN model for seizure classification
   - Address class imbalance using appropriate techniques

3. Model Evaluation**
   - Evaluate performance using Accuracy, Precision, Recall, and F1-score
   - Analyze confusion matrix
   - Compare baseline vs CNN performance

## **Next Milestones**
* Complete preprocessing and dataset preparation
* Train baseline model and record performance
* Implement CNN architecture
* Perform hyperparameter tuning
* Finalize evaluation and documentation

## **Files**
* Project Proposal.pdf` — project proposal and methodology