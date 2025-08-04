# Heart Stroke Prediction Web App

This project is a Streamlit-based web application that predicts the risk of heart disease using a machine learning model.

## Features
- User-friendly interface for inputting health parameters
- Predicts risk of heart disease based on input
- Uses a trained KNN model

## How to Run
1. Create and activate a Python virtual environment:
   ```
   python -m venv venv
   venv\Scripts\activate
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Start the Streamlit app:
   ```
   streamlit run app.py
   ```

## Files
- `app.py`: Main Streamlit application
- `requirements.txt`: Python dependencies
- `knn_heart_model.pkl`, `heart_scaler.pkl`, `heart_columns.pkl`: Model and preprocessing files

## Author
Kalash
