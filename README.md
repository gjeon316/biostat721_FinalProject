# BIOSTAT 721 - Final Project: Confidence Interval Simulation & Mortality Analysis
Author: Gaeun Jeon
Date: December 3, 2026

## Purpose
* This project evaluates the performance (coverage probability and average interval width) of Asymptotic (Wald), Wilson, and Exact 95% confidence intervals across varying sample sizes and true proportions through a simulation study. 
* Based on the simulation results, the Wilson method is then applied to analyze overall and sex-stratified mortality rates in a sample patient dataset.

## Data Source
* Simulation Study: synthetic binomial data generated in R (10,000 simulations per condition across $n \in \{10, 20, 40, 100\}$ and $\theta \in \{0.05, 0.15\}$)
* Mortality Analysis: `mortality_data.csv`, containing patient ID (id), mortality status (death), and patient sex (sex) for 62 patients (with -999 coded as missing values)

## File Structure
* `final_report_721.Rmd`: main R Markdown source file containing the simulation functions, visualizations, data cleaning, and gt summary tables
* `mortality_data.csv`: sample mortality dataset
* `README.md`: project documentation

## How to Reproduce
1. Ensure R and RStudio are installed.
2. Place `final_report_721.Rmd` and `mortality_data.csv` in the same folder
3. Install the required R packages by running:
   ```r
   install.packages(c("tidyverse", "Hmisc", "gt"))
   ```