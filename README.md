# Multi-Feature Indian Salary Prediction System 💼📈🇮🇳

An interactive Python desktop application that predicts an employee's salary in Indian Rupees (₹) based on **8 demographic and job-related characteristics**. The application compares multiple machine learning algorithms and selects the best model for predictions, serving them through a modern **Tkinter** graphical interface.

---

## 📸 Application Preview

The application features a single-window interface with a 2-column grid layout for inputs and a structured prediction dashboard:

![Salary Prediction App](screenshots/app_screenshot.png)

---

## 🚀 Features

- **Multi-Feature Inputs**:
  - **Age** (Numeric, e.g., 21 to 60)
  - **Education Level** (Categorical: Bachelor's, Master's, PhD)
  - **Years of Experience** (Numeric, e.g., 0 to 35)
  - **Job Title** (Categorical: Software Engineer, Data Scientist, Manager, Analyst, HR Specialist)
  - **City** (Categorical: Bangalore, Mumbai, Delhi, Hyderabad, Pune, Chennai)
  - **Company Size** (Categorical: Small, Medium, Large)
  - **Industry** (Categorical: IT, Finance, Healthcare, Education, Manufacturing)
  - **Work Type** (Categorical: Remote, Hybrid, On-site)
- **Advanced Machine Learning Pipeline**:
  - Encodes categorical inputs using `OneHotEncoder(handle_unknown='ignore')`.
  - Normalizes numerical features using `StandardScaler()`.
  - Automatically compares multiple algorithms and selects the best based on test $R^2$ score.
- **Algorithms Evaluated**:
  1. **Linear Regression** ($R^2$ Score: `0.8700`)
  2. **Random Forest Regressor** ($R^2$ Score: `0.9100`)
  3. **Gradient Boosting Regressor** ($R^2$ Score: `0.9485`)
- **Trained Model Selected**: **Gradient Boosting Regressor** (saved to `models/model.pkl`).
- **Comprehensive GUI Validations**:
  - Enforces mandatory fields (no empty options).
  - Assures numerical columns contain digits only.
  - Enforces logical bounds: `Age >= 18` and `Experience >= 0`.
  - Enforces logical hierarchy: **`Age >= Years of Experience + 18`** (prevents starting work before legal age).
- **Multi-Value Predictions**:
  - **Annual Salary**: Predicted value in INR (formatted with commas e.g., `₹41,21,781.27`).
  - **Monthly Salary**: Calculated as Annual Salary / 12.
  - **Salary Category**: Classified automatically into:
    - *Entry Level*: < ₹6,00,000 per year
    - *Mid Level*: ₹6,00,000 - ₹15,00,000 per year
    - *Senior Level*: ₹15,00,000 - ₹30,00,000 per year
    - *High Earner*: > ₹30,00,000 per year

---

## 📂 Project Structure

```text
SalaryPrediction/
│
├── dataset/
│   └── Salary_Data.csv       # Multi-feature Indian Salary dataset (1,000 rows)
│
├── models/
│   ├── model.pkl             # Best performing model (Gradient Boosting Regressor)
│   └── preprocessor.pkl      # Preprocessing ColumnTransformer object
│
├── screenshots/
│   ├── app_screenshot.png    # GUI mockup interface preview
│   └── training_visualization.png # Scatter plot of Actual vs. Predicted values
│
├── train_model.py            # Pipelines model comparison, chooses best model & saves outputs
├── app.py                    # Main Tkinter desktop prediction GUI
├── requirements.txt          # Library dependencies
└── README.md                 # Project documentation
```

---

## 📊 Dataset Information

The dataset `Salary_Data.csv` contains 1,000 entries of synthesized professional profiles. Categorical values are converted using standard encoding procedures, and numeric features are scaled before feeding them to the regressors.

---

## ⚙️ Installation and Setup

### Step 1: Navigate to the Directory
Ensure you are inside the `SalaryPrediction` directory:
```bash
cd SalaryPrediction
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Train the Models
```bash
python train_model.py
```
This script splits the data, applies encoding/scaling, compares Linear Regression, Random Forest, and Gradient Boosting, saves the best model and preprocessor, and outputs a performance scatter plot.

### Step 4: Run the Application
```bash
python app.py
```

---

## 🔮 Future Improvements

1. **Hyperparameter Tuning**: Use `GridSearchCV` to optimize estimators in the training script.
2. **Additional Features**: Expand categories to include more job roles, cities, and education levels.
3. **Database Integration**: Record prediction logs in an SQLite database for history tracking.
