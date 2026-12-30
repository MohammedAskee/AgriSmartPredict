# AgriSmartPredict

AgriSmartPredict is a Flask-based crop recommendation application that uses a machine learning model to suggest a suitable crop from soil and environmental measurements.

Users enter nitrogen, phosphorus, potassium, temperature, humidity, pH, and rainfall values through a web form. The application sends those values to the trained model and displays the predicted crop.

## Features

- Web-based crop prediction form
- Random Forest model trained on agricultural measurements
- Pre-trained `model.pkl` included for immediate use
- Flask backend with a simple HTML and CSS interface
- Support for 22 crop classes

## Supported Crops

Apple, banana, blackgram, chickpea, coconut, coffee, cotton, grapes, jute, kidneybeans, lentil, maize, mango, mothbeans, mungbean, muskmelon, orange, papaya, pigeonpeas, pomegranate, rice, and watermelon.

## Technology Stack

- Python
- Flask
- NumPy
- Pandas
- Scikit-learn
- HTML and CSS
- Pickle

## Project Structure

```text
AgriSmartPredict/
├── app.py                       # Flask application and prediction route
├── model.py                     # Model training and serialization script
├── model.pkl                    # Serialized trained Random Forest model
├── Crop_recommendation.csv      # Training dataset
├── templates/
│   └── index.html               # Web form and prediction output
├── static/
│   ├── styles.css               # Page styling
│   └── backround-img.jpg        # Background image
└── README.md
```

## Dataset

`Crop_recommendation.csv` contains 2,200 records across 22 crop labels. Each record has the following columns:

| Column | Description |
| --- | --- |
| `N` | Nitrogen content in soil |
| `P` | Phosphorus content in soil |
| `K` | Potassium content in soil |
| `temperature` | Temperature in degrees Celsius |
| `humidity` | Relative humidity in percent |
| `ph` | Soil pH value |
| `rainfall` | Rainfall in millimeters |
| `label` | Recommended crop |

## Getting Started

### Prerequisites

- Python 3.8 or newer
- `pip`

### Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/MohammedAskee/AgriSmartPredict.git
cd AgriSmartPredict
```

Create and activate a virtual environment:

**Windows**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux/macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install flask numpy pandas scikit-learn
```

### Run the Application

Start the Flask development server:

```bash
python app.py
```

Open `http://127.0.0.1:5000/` in a browser.

Enter values for all seven measurements, then select **Predict**. The result is displayed beneath the form.

## Example Input

| Measurement | Example value |
| --- | --- |
| Nitrogen | 117 |
| Phosphorus | 32 |
| Potassium | 34 |
| Temperature | 26.27 |
| Humidity | 52.13 |
| pH | 6.76 |
| Rainfall | 127.18 |

## Prediction Endpoint

The application also exposes a form-based POST endpoint:

```text
POST /predict
```

Send the following form fields:

```text
Nitrogen
Phosphorus
Potassium
temperature
humidity
pH
rainfall
```

The endpoint returns the rendered HTML page containing the crop prediction.

## Retrain the Model

To regenerate `model.pkl` with the dataset in this repository:

```bash
python model.py
```

The training script:

1. Loads `Crop_recommendation.csv`
2. Splits the data into 80% training and 20% test records
3. Trains a `RandomForestClassifier`
4. Saves the trained model as `model.pkl`

## Notes

- Run `app.py` from the repository root so Flask can locate `model.pkl`, `templates`, and `static`.
- The development server is enabled with `debug=True` and is intended for local development, not production deployment.
- Predictions depend on the quality and representativeness of the supplied measurements.
