# Overview
This repository provides the implementation for the paper titled
“A distributional analysis of individual differences in baseball pitching using location–scale regression model.”

This study used location–scale regression to investigate how individual differences in baseball pitching movements vary with ball velocity. Specifically, we analyzed two types of biomechanical features: (1) kinematic and kinetic features with reported significant correlations with ball velocity and (2) inter-limb coordination features extracted using multivariate functional principal component analysis (mFPCA). For both types of features, parametric bootstrap tests were performed to examine changes in individual variability with ball velocity at the individual-feature level and across features.

The following sections describe the data and code included in this repository and provide instructions for their implementation. For details of the analysis results, please refer to the original paper [1].

# Repository Structure

├─ kinematic_kinetic_analysis.ipynb &nbsp;&nbsp;&nbsp; Code for the analysis of kinematic and kinetic features (Section 3.1).

├─ coordination_analysis.ipynb &nbsp;&nbsp;&nbsp; Code for mFPCA and the analysis of inter-limb coordination features (Section 3.2).

├─ dataset ─ mat ─ cv_data.mat &nbsp;&nbsp;&nbsp; Kinematic and kinetic feature data. X contains nine biomechanical features for each pitcher (Pitchers × Features), and Y contains the corresponding mean ball velocities (mph). The columns of X correspond to stride length, pivot leg GRF, stride leg GRF, knee angle change, normalized trunk rotation velocity, forward trunk tilt, lateral trunk tilt, shoulder joint movement (SJM), and maximum external rotation (MER), respectively.

├─ dataset ─ mat ─ mfpca_data.mat &nbsp;&nbsp;&nbsp; Time-normalized joint angle data (Pitchers × Trials × Time points × Joints). X contains the joint angle trajectories of the five selected fastballs for each pitcher, with 101 time points per trial. The four joints are the throwing elbow, leading elbow, pivot knee, and leading knee, respectively. Y contains the corresponding mean ball velocities (mph).

├─ results ─ kinematic_kinetic &nbsp;&nbsp;&nbsp; Folder containing the results of the analysis of kinematic and kinetic features. The figure and csv subfolders contain the generated figures and numerical results, respectively.

├─ results ─ coordination &nbsp;&nbsp;&nbsp; Folder containing the results of mFPCA and the analysis of inter-limb coordination features. The figure and csv subfolders contain the generated figures and numerical results, respectively.

├─ README.md &nbsp;&nbsp;&nbsp; This file

# Installation
This project is designed to run in the Google Colaboratory environment.

1. Download this repository and upload it to your Google Drive.

2. Edit the file paths at the beginning of each .ipynb file to match your environment.

3. Run each notebook. The output folders are created automatically.

# Requirements
A Google account with access to Google Colab and Google Drive.
The notebooks use NumPy, SciPy, pandas, Matplotlib, statsmodels, and tqdm, which are included in the standard Google Colab environment.

# Citation
[1] coming soon
