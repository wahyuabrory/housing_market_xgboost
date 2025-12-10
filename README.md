# Real Estate Analytics & Price Prediction Dashboard

A modern, interactive Streamlit application designed to analyze the Indonesian real estate market and estimate property prices using machine learning. This project combines robust data analysis with a user-friendly prediction tool powered by an XGBoost model.

## 🌟 Key Features

### Market Analysis Dashboard

Gain deep insights into current property trends with interactive visualizations:

- **Key Metrics Overview**: Instant view of total properties, average prices, land area, and top locations.
- **Geographic Distribution**: Bar chart showing property density across major cities (e.g., Surabaya, Jakarta, Bandung).
- **Price Distribution**: Histogram visualizing the spread of property prices, with outlier filtering for accuracy.
- **Correlation Heatmap**: Analyze relationships between features like price, land area, and number of rooms.
- **Price vs. Area Analysis**: Scatter plot exploring how land size impacts market value.
- **Certificate Analysis**: Breakdown of property ownership types (SHM, HGB, etc.).

### I Price Estimator

Estimate the fair market value of a property based on its characteristics:

- **Input Details**: customizable inputs for Location, Bedrooms, Bathrooms, Floors, Land/Building Area, Garage capacity, Electricity, and Certificate type.
- **Smart Prediction**: Uses a pre-trained **XGBoost** model to generate precise price estimates.
- **Instant Results**: Get real-time price predictions formatted in IDR (Millions/Billions).

## Tech Stack

- **Framework**: Streamlit
- **Language**: Python
- **Data Manipulation**: Pandas, NumPy
- **Visualization**: Plotly (Interactive), Matplotlib, Seaborn
- **Machine Learning**: XGBoost, Scikit-learn, Joblib
- **UI/UX**: Custom CSS (Google Fonts: Inter & Outfit), Streamlit Option Menu

## 📁 Project Structure

```
├── app.py                            # Main Streamlit application
├── rumah123.csv                      # Dataset (Property listings)
├── model_prediksi_harga_xgboost.sav  # Trained XGBoost model
├── requirements.txt                  # Python dependencies
├── exploratory_data_analysis.ipynb   # Notebook for EDA and Model Training
└── README.md                         # Project documentation
```

## Installation & Setup

1.  **Clone the repository** (if applicable) or navigate to the project folder.

2.  **Create a Virtual Environment** (Recommended):

    ```bash
    # Windows
    python -m venv .venv
    .venv\Scripts\activate

    # macOS/Linux
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3.  **Install Dependencies**:

    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Application**:
    ```bash
    streamlit run app.py
    ```

## Model & Data

- **Data Source**: The dataset (`rumah123.csv`) contains property listings scraped from Rumah123, including features like price, location, land area, building area, and more.
- **Model**: An **XGBoost Regressor** was trained on this data to predict property prices. The model handles categorical/numerical features and is saved as `model_prediksi_harga_xgboost.sav`.

## UI/UX Design

The application features a premium, polished interface:

- **Custom Color Palette**: Harmonious usage of Blues (Primary) and Emerald/Amber accents.
- **Responsive Components**: Rounded cards, smooth hover effects, and modern typography.
- **Clean Layout**: Organized tabs and columns for a clutter-free experience.
