# Spotify Popularity & Valence Prediction (Spark)

Authors: Benjamin Evans, Rohan Enagala, Cody Viscardis, Nicholas Dubauskas

Notebook: `spark_spotify_popularity.ipynb`

What’s inside:
- PySpark ML pipelines for regression (popularity, valence) and genre classification.
- StringIndexer/OneHotEncoder + VectorAssembler feature engineering across 50k+ tracks.
- Model comparisons: Linear Regression, Random Forest Regressor, Gradient Boosted Trees, plus a genre classifier.
- Example metrics from the notebook: RF popularity RMSE ~6.57, R² ~0.15; GBT valence R² ~0.38; genre classifier accuracy ~0.40.
- Visual diagnostics (seaborn/matplotlib) for feature importance and distribution checks.

Run it:
- Install PySpark: `pip install pyspark seaborn matplotlib`.
- Provide the dataset at `data/data_50k.csv` (see notebook schema). Adjust Spark memory configs if needed; sample config in the notebook uses 16g driver/executor.
- Execute cells to reproduce training, evaluation, and plots; swap models or param grids to tune further.
