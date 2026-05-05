# 🌾 KissanAI — Revolutionizing Agriculture with AI

> Empowering Indian farmers with multilingual, voice-enabled, AI-powered solutions for smarter farming.

---

## 📌 Overview

**KissanAI** is an intelligent agricultural platform designed to assist Indian farmers with data-driven decisions. It combines machine learning models, deep learning, and a modern web interface to provide actionable insights on crop selection, disease detection, yield forecasting, and market pricing — all accessible in multiple Indian languages.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🌱 **Crop Recommendation** | Suggests the best crop based on soil nutrients, pH, rainfall, and temperature |
| 🐛 **Pest & Disease Detection** | Detects plant diseases from leaf images using a deep learning model |
| 📈 **Crop Yield Prediction** | Forecasts crop yield based on region, season, and farming inputs |
| 💹 **Market Price Analysis** | Predicts commodity prices based on state, district, variety, and season |
| 🗣️ **Multilingual Voice Support** | Supports native Indian languages with voice input/output |
| 🌙 **Dark / Light Mode** | Responsive UI with theme toggle |

---

## 🗂️ Project Structure

```
kissan-ai/
│
├── templates/                   # Jinja2 / HTML frontend templates
│   ├── seproject.html           # Main landing page (KissanAI homepage)
│   ├── crop_recommendation.html # Crop recommendation form & results
│   ├── pest_detection.html      # Plant disease detection page
│   ├── crop_yield.html          # Crop yield prediction form
│   ├── market_main.html         # Market price analysis form
│   ├── market_result.html       # Market analysis results page
│   └── practice.html            # Development/test template
│
├── models/                      # Pre-trained ML/DL models
│   ├── crop recommendation/
│   │   ├── model.pkl            # Trained classification model
│   │   ├── minmaxscaler.pkl     # MinMax feature scaler
│   │   └── standscaler.pkl      # Standard feature scaler
│   ├── pest_detection/
│   │   └── plant_disease_model.keras   # EfficientNetB4-based CNN model
│   ├── crop yield/
│   │   ├── dtr.pkl              # Decision Tree Regressor
│   │   └── preprocesser.pkl     # Feature preprocessor
│   └── market analysis/
│       ├── crop_price_model.pkl # Price prediction model
│       ├── le_state.pkl         # Label encoder — State
│       ├── le_district.pkl      # Label encoder — District
│       ├── le_commodity.pkl     # Label encoder — Commodity
│       └── le_variety.pkl       # Label encoder — Variety
│
├── crop_static/                 # Static assets
│   ├── *.jpg / *.png            # Crop images (rice, mango, cotton, etc.)
│   └── Farmer_s_Sunset_Tractor_Video.mp4
│
└── crops_webs-main/             # Notebooks & supplementary files
    ├── Pest_detection.ipynb     # Model training notebook (Google Colab)
    └── practice.html
```

---

## 🤖 ML Models

### 1. Crop Recommendation
- **Algorithm:** Classification model (scikit-learn)
- **Inputs:** Nitrogen, Phosphorus, Potassium, Temperature, Humidity, pH, Rainfall
- **Output:** Recommended crop name
- **Preprocessing:** MinMaxScaler + StandardScaler

### 2. Plant Disease / Pest Detection
- **Architecture:** EfficientNetB4 (Transfer Learning, fine-tuned)
- **Framework:** TensorFlow / Keras
- **Input:** Leaf image (160×160 px)
- **Dataset:** Plant Leaves Diseases Dataset with Augmentation (Mendeley)
- **Training:** 6 initial epochs + 10 fine-tune epochs
- **Output:** Disease class label

### 3. Crop Yield Prediction
- **Algorithm:** Decision Tree Regressor
- **Inputs:** Crop type, state, season, area
- **Output:** Estimated yield (tons/hectare)

### 4. Market Price Analysis
- **Algorithm:** Regression model (scikit-learn)
- **Inputs:** State, District, Commodity, Variety, Season/Month
- **Output:** Predicted market price (₹/quintal)
- **Encoders:** Separate Label Encoders for categorical features

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, Flask |
| **Frontend** | HTML5, Tailwind CSS, JavaScript |
| **ML/DL** | scikit-learn, TensorFlow/Keras |
| **Model Format** | `.pkl` (joblib/pickle), `.keras` |
| **Notebook** | Jupyter / Google Colab |
| **Fonts & Icons** | Google Fonts (Inter), SVG icons |

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
pip
```

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/kissan-ai.git
cd kissan-ai

# Install dependencies
pip install flask scikit-learn tensorflow numpy pandas Pillow
```

### Run the App

```bash
python app.py
```

Then open your browser at `http://localhost:5000`

---

## 📊 Supported Crops

Rice, Wheat, Maize, Jute, Cotton, Coconut, Papaya, Orange, Apple, Mango, Grapes, Watermelon, Muskmelon, Banana, Pomegranate, Lentil, Kidney Beans, Pigeon Peas, Moth Beans, Mung Beans, Black Gram, and more.

---

## 🌐 Multilingual Support

KissanAI supports multiple Indian regional languages including Hindi, Telugu, Tamil, Kannada, Bengali, Marathi, and more — making it accessible to farmers across India regardless of literacy level.

---

## 📓 Model Training

The pest/disease detection model was trained using Google Colab. To retrain:

1. Open `crops_webs-main/Pest_detection.ipynb` in Google Colab
2. Download and extract the Mendeley plant disease dataset
3. Run all cells — the notebook handles splitting, preprocessing, training, fine-tuning, and saving the model

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is intended for educational and research purposes. Please check individual dataset licenses before commercial use.

---

## 🙏 Acknowledgements

- [Mendeley Plant Diseases Dataset](https://data.mendeley.com/datasets/tywbtsjrjv)
- [TensorFlow / Keras EfficientNet](https://www.tensorflow.org/api_docs/python/tf/keras/applications/EfficientNetB4)
- [Tailwind CSS](https://tailwindcss.com/)
- All farmers of India 🇮🇳 who inspired this project
