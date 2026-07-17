# 🏥 AI Disease Prediction System

An AI-powered web application that predicts diseases based on patient symptoms using Machine Learning. The system allows users to upload a medical dataset, enter patient details, and receive disease predictions with confidence scores through a simple web interface.

---

## 📌 Features

- 📂 Upload Medical Dataset (CSV)
- 🤖 Machine Learning Disease Prediction
- 📝 User-Friendly Patient Information Form
- 📊 Predict Disease with Confidence Score
- ⚡ Fast Prediction Results
- 💻 Responsive Web Interface

---

# 📸 Project Screenshots

## 🏠 Home Page

<p align="center">
<img src="results/home_page.png" width="900">
</p>

---

## 📝 Enter Patient Details

<p align="center">
<img src="results/main_page.png" width="350">
</p>

---

## ✅ Prediction Result

<p align="center">
<img src="results/test_1.png" width="350">
</p>

---

# 🚀 Technologies Used

- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Joblib
- Machine Learning
- HTML/CSS (Streamlit UI)

---

# 📂 Project Structure

```
Disease-Prediction-System/
│
├── dataset/
│   └── medical_dataset.csv
│
├── model/
│   └── disease_prediction_model.pkl
│
├── screenshots/
│   ├── home_page.png
│   ├── input_page.png
│   └── prediction_result.png
│
├── app.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

# ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/jaswanthnelluri/Disease-Prediction-System-.git
```

Move into the project folder

```bash
cd Disease-Prediction-System-
```

Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Run the Application

```bash
streamlit run app.py
```

Open your browser

```
http://localhost:8501
```

---

# 🖥️ How to Use

1. Launch the application.
2. Upload the medical dataset (.csv).
3. Wait until the dataset and model load successfully.
4. Enter patient information.
5. Click **Predict Disease**.
6. View the predicted disease and confidence score.

---

# 📊 Input Parameters

| Feature | Description |
|----------|-------------|
| Age | Patient Age |
| Fever | Fever Present |
| Cough | Cough Present |
| Fatigue | Fatigue |
| Headache | Headache |
| Nausea | Nausea |
| Dizziness | Dizziness |
| Chest Pain | Chest Pain |
| Shortness of Breath | Breathing Difficulty |
| Sore Throat | Sore Throat |
| Body Pain | Body Pain |
| Blood Pressure | Blood Pressure |
| Sugar Level | Blood Sugar |
| Oxygen Level | Oxygen Saturation |

---

# 🎯 Output

The model predicts:

- Disease Name
- Prediction Confidence Score

Example

```
Predicted Disease : Flu

Confidence Score : 78%
```

---

# 📦 Requirements

Install all required packages using:

```bash
pip install -r requirements.txt
```

Example packages

```
streamlit
pandas
numpy
scikit-learn
joblib
```

---

# 🔮 Future Enhancements

- Deep Learning Models
- Medical Report Upload
- PDF Report Generation
- Doctor Recommendation System
- Medicine Recommendation
- Multi-Disease Prediction
- User Authentication
- Cloud Deployment

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Jaswanth Nelluri**

GitHub:
https://github.com/jaswanthnelluri

---

⭐ If you like this project, don't forget to Star the repository!
