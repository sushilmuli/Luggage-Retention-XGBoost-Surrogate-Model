# Luggage-Retention-XGBoost-Surrogate-Model
AI-Based XGBoost Surrogate Model for Luggage Retention Analysis using FEA-generated datasets

## Project Overview

This project develops an XGBoost-based surrogate model for Luggage Retention (LR) analysis.

Traditional finite element simulations require significant computational time. The developed machine learning model predicts structural responses directly from design parameters.

## Input
-Frame Thickness
-Cross Tube Thickness
-Material Yield Strength
-Recliner Torque

## Outputs
-Maximum Stress (MPa)
-Intrusion (mm)

## Methodology
-Generate FEA design dataset
-Train XGBoost Regressor
-Evaluate using MAE, RMSE and R²
-Deploy surrogate model for rapid design exploration

## Results
-MAE     15.94
-RMSE	  20.17
-R²	   > 0.90

## Engineering Benefits
-Eliminates repetitive FEA runs
-Accelerates design optimization
-Supports AI-driven CAE workflows
-The surrogate model significantly reduces design iteration time and enables AI-assisted engineering decision making.
