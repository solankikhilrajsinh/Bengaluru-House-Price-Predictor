## Bengaluru House Price Prediction System
This project is a Bengaluru House Price Prediction System developed using Python, Flask, HTML, CSS, and Bootstrap. It uses machine learning models including Linear Regression, Lasso, and Ridge Regression to estimate property prices based on user-selected features. The system is trained on the Bengaluru House Price Dataset and provides accurate predictions through a simple, responsive web interface.


## Features
- Predicts house prices based on location, BHK type, number of bathrooms, and square footage
- Interactive web-based UI for user input
- Flask backend for handling model processing and prediction logic
- Clean data preprocessing including handling missing values and removing outliers
- Multiple ML models (Linear, Lasso, Ridge) for improved accuracy and comparison
- Scalable and modular project architecture


## Tech Stack
- Python
- Flask (Backend)
- HTML, CSS, Bootstrap (Frontend)
- Pandas, NumPy
- Scikit-learn


## Bengaluru House Price Dataset
The project uses the Bengaluru House Price Dataset, which includes features such as:
 - Location
 - Square footage
 - BHK
 - Bathrooms
 - Price
 - Additional housing attributes

The dataset is cleaned, processed, and encoded to prepare it for model training.


## How It Works
1. The dataset is preprocessed by removing outliers, handling missing values, and converting location data into numerical form using one-hot encoding.
2. Linear Regression, Lasso Regression, and Ridge Regression models are trained and evaluated.
3. The Flask backend loads the final model and processes user inputs including location, BHK, bathrooms, and square footage.
4. The model predicts the estimated house price based on the provided details.
5. The frontend displays the result through a responsive Bootstrap-based interface.


## Conclusion
The Bengaluru House Price Prediction System provides a reliable and user-friendly way to estimate property prices using machine learning. With a clean UI, robust preprocessing, and multiple regression models, it offers accurate predictions and smooth end-to-end functionality. This project demonstrates strong full-stack development skills and practical application of ML for real estate analytics.

