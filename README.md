# 🎓 Udemy Subscriber Predictor

This project predicts the number of subscribers for Udemy courses using **Machine Learning** models such as **Random Forest, Gradient Boosting, and KNN**.  
It is designed to analyze course features (ratings, reviews, pricing, discounts, etc.) and estimate potential subscriber counts.

---

## 📊 Features
- Exploratory Data Analysis (EDA) on Udemy dataset
- Feature engineering (ratings, discount percentage, price)
- Machine Learning models:
  - Linear Regression
  - Random Forest Regressor
  - Gradient Boosting Regressor
  - XGBoost Regressor
- Performance metrics: **R² Score** and **Mean Absolute Error (MAE)**
- Model saved as `.pkl` file for reuse

---

## 📂 Project Structure
Udemy_Subscriber_Predictor/
│── Udemy_courses_analysis.ipynb
│── models/
│ └── udemy.pkl # Trained ML model
│── data/
│ └── udemy_dataset.csv # (optional, if dataset is shareable)
│── requirements.txt # Python dependencies
│── README.md # Project documentation
│── .gitignore # Ignore unnecessary files

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Puneet1223/UdemyCourse_ML_Project.git
cd UdemyCourse_ML_Project
Install dependencies:
pip install -r requirements.txt

```
▶️ Usage (with VS Code)
Open the project folder in VS Code
```bash
code Udemy_courses_analysis
```
Make sure your Python environment (e.g., ml_env) is selected in VS Code.
Press Ctrl+Shift+P → Python: Select Interpreter → choose your environment.
Open the notebook:
Navigate to notebooks/model_training.ipynb
Run the cells directly in VS Code’s built-in Jupyter Notebook support
(Optional) If you prefer scripts:
Write Python scripts in scripts/ folder 
Run inside terminal:
python scripts/train.py

📈 Results
Best Model: Random Forest Regressor
R² Score: ~0.82
MAE: ~1871
The model demonstrates strong predictive performance on the Udemy dataset.

🚀 Future Improvements
Hyperparameter tuning with GridSearchCV / Optuna
Deployment via Flask / FastAPI
Integration with real-time course data
