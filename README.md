Iris Dataset Interactive Dashboard (Dash)
Overview

This project presents an interactive web-based dashboard built with Plotly Dash to explore the well-known Iris Dataset. The application allows users to visualize feature distributions, compare species characteristics, and examine feature correlations through dynamic and responsive charts.

Features

The dashboard includes:

1. Interactive Feature Distribution

Users can select any numerical feature (sepal length, sepal width, petal length, petal width).

Histogram automatically updates to show the distribution of the selected feature.

Species-based color separation for comparative insights.

2. Correlation Heatmap

Displays correlation values between the four numerical features.

Interactive, color-coded heatmap for quick pattern identification.

Helps reveal relationships such as petal_length vs petal_width correlations.

Tech Stack

Python

Dash (Plotly)

Plotly Express

Pandas

How to Run the App
1. Install Dependencies

You can install required libraries using:

pip install dash plotly pandas

2. Run the Application
python app.py

3. View in Browser

Once running, open:

http://127.0.0.1:8050/


The dashboard will be available locally.

Code Summary

Loads dataset via Pandas.

Provides a dropdown for feature selection.

Updates histogram dynamically through Dash callbacks.

Renders a static correlation heatmap using Plotly Express.

Uses Plotly’s clean plotly_white theme for readability.

Example Visualizations

Distribution histograms by species

Correlation heatmap for numerical features

Possible Enhancements

Add pairplot-like scatter matrix using Plotly

Add dropdown to switch between multiple visualizations

Add model prediction component (e.g., species classifier)

Deploy using Heroku, Render, or Dash Enterprise

Purpose

This dashboard serves as an educational and analytical tool for exploring the Iris dataset interactively. It supports data visualization learning, beginner machine learning workflows, and demonstration of Dash application development.
