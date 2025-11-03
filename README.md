Gesture Dataset EDA – Skill 4

Mini Project: Dataset Exploration and Visualization using Pandas & OpenCV

Overview

This project performs an Exploratory Data Analysis (EDA) on a small gesture dataset containing rock, paper, and scissors images. The goal is to inspect, summarize, and visualize the dataset before any machine learning workflow.

Key operations include:

Scanning and structuring the dataset into a Pandas DataFrame

Counting and analyzing the number of images per class

Generating distribution plots for class balance

Displaying sample images in a grid for visual inspection

Dataset Structure
data/
├─ rock/         # Images of 'rock' gestures
├─ paper/        # Images of 'paper' gestures
└─ scissors/     # Images of 'scissors' gestures
notebooks/
└─ eda.ipynb     # Jupyter notebook performing EDA
README.md        # Project documentation

Usage Instructions

Place your images in the corresponding folders (data/rock, data/paper, data/scissors).
Open notebooks/eda.ipynb in Jupyter Notebook or VS Code with Jupyter extension.
Run all cells sequentially to perform:
Dataset loading and structuring
Class distribution computation
Bar chart plotting
Sample images visualization


Technical Details
Python Libraries Used: pandas, matplotlib, opencv-python
DataFrame Columns:
file → Path to image
label → Class label (rock/paper/scissors)

Plots:
Bar chart → Visualizes number of images per class
Image grid → Random samples from each class to inspect dataset quality


Screenshots
### Class Distribution
![Bar chart](image-1.png)
### Sample Images Grid
![Sample Images Grid](image-2.png)
