# Data Directory

This directory contains the datasets used in the diabetes prediction project.

# Directory Structure

raw/: Original, unmodified CDC BRFSS 2015 dataset.

processed/: Cleaned and transformed datasets generated during preprocessing.

# Dataset Source

The data used in this project comes from the CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015 survey.

Official source: https://www.cdc.gov/brfss/annual_data/annual_2015.html

# Instructions

 1. Download the 2015 BRFSS dataset from the official CDC website.

 2. Place the downloaded dataset in the raw/ directory.

 3. Run the R data-cleaning scripts located in the R/ directory.

 4. The cleaned dataset will be saved in the processed/ directory.

# Data Management

The original and processed datasets are excluded from Git tracking to avoid unnecessary repository size and redistribution of external data. The scripts required to reproduce the data preparation process are included in this repository.