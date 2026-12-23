# Square One — Task 1: Chess Player Rating (Elo) Prediction

* **Name:** Your Full Name
* **Roll Number:** Your Roll Number
* **Overview:** This project uses machine learning to predict the chess ratings (Elo) of both White and Black players from game data. I cleaned the raw dataset, extracted 32 numeric features from the move lists, and compared three models (LightGBM, XGBoost, and CatBoost). After tuning LightGBM with Optuna, I combined all three models (`0.4 * LightGBM + 0.3 * XGBoost + 0.3 * CatBoost`) to create the final `submission.csv`.
