# 🌾 Crop Recommendation System

A Machine Learning powered web application that recommends the most suitable crop to grow based on specific soil and environmental parameters. This tool aims to help farmers and agricultural enthusiasts make data-driven decisions to optimize crop yield.

## 🚀 Overview

The **Crop Recommendation System** uses a trained Random Forest (or similar) classification model to analyze soil nutrients (Nitrogen, Phosphorus, Potassium, pH) and climatic conditions (Temperature, Humidity, Rainfall) to suggest the ideal crop from a variety of options.

## ✨ Features

- **Interactive Dashboard:** User-friendly interface built with Streamlit.
- **Real-time Prediction:** Instant crop recommendations based on slider inputs.
- **Data Visualization:** Clean overview of entered soil and climate parameters.
- **Responsive Design:** Works seamlessly on both desktop and mobile browsers.
- **Precision Agriculture:** Helps in minimizing crop failure by suggesting the right crop for the right conditions.

## 🛠️ Tech Stack

- **Frontend:** [Streamlit](https://streamlit.io/)
- **Machine Learning:** Scikit-Learn, NumPy, Pandas
- **Model Serialization:** Pickle
- **Language:** Python 3.x

## 📋 Input Parameters

The system takes the following 7 parameters into account:
1. **Nitrogen (N):** Ratio of Nitrogen content in soil.
2. **Phosphorus (P):** Ratio of Phosphorous content in soil.
3. **Potassium (K):** Ratio of Potassium content in soil.
4. **pH value:** Soil acidity or alkalinity.
5. **Temperature (°C):** Ambient temperature.
6. **Humidity (%):** Relative humidity in the air.
7. **Rainfall (mm):** Total rainfall in the region.

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/crop-recommendation-system.git
   cd crop-recommendation-system
   ```

2. **Create a virtual environment (Optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   streamlit run app.py
   ```

## 📂 Project Structure

```text
├── app.py                # Main Streamlit application script
├── crop_model.pkl        # Pre-trained ML model
├── scaler.pkl            # Scaler object for input normalization
├── label_encoder.pkl     # Encoder for crop labels
├── requirements.txt      # List of required Python packages
└── README.md             # Project documentation
```

## 📸 Screenshots

*(Add your screenshots here after deploying or running locally)*

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the model accuracy or add new features:
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---
**Developed with ❤️ for Sustainable Agriculture.**
