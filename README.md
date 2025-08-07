
# 🧮 Linear Regression – AIML Task 3

This project demonstrates the implementation of **Simple and Multiple Linear Regression** to predict housing prices using Python. It utilizes **Scikit-learn**, **Pandas**, and **Matplotlib** for data preprocessing, model building, evaluation, and visualization.

---

## 📁 Project Structure

```
aiml-3-linear-regression/
│
├── outputs/                     # All output visualizations
│   ├── area_vs_price_regression.png
│   ├── residuals_plot.png
│   ├── actual_vs_predicted.png
│
├── Housing.csv                  # Dataset (downloaded from Kaggle)
├── linear_regression.py        # Script for model training and visualization
├── README.md                   # Project documentation
```

---

## 🧠 Objective

- Understand and apply **Linear Regression**
- Predict housing prices using features like area, bedrooms, etc.
- Evaluate model performance
- Visualize regression line and residuals
- Interpret coefficients

---

## ⚙️ Tools & Libraries Used

- Python 3.x
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn (optional)
- VS Code / Jupyter Notebook

---

## 📊 Key Features

- Data preprocessing with one-hot encoding
- Train-test split using `train_test_split`
- Linear regression model with `sklearn.linear_model.LinearRegression`
- Evaluation using:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - R² Score
- Visualizations:
  - Regression line for `area` vs `price`
  - Residual plot
  - Actual vs Predicted values

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/soumya-grandhi/aiml-3-linear-regression.git
   cd aiml-3-linear-regression
   ```

2. Install required packages:
   ```bash
   pip install pandas matplotlib scikit-learn
   ```

3. Place the `Housing.csv` file in the project directory (from [Kaggle Dataset](https://www.kaggle.com/datasets/harishkumardatalab/housing-price-prediction)).

4. Run the script:
   ```bash
   python linear_regression.py
   ```

All generated plots will be saved in the `outputs/` folder.

---

## 📬 Contact

For any questions or suggestions, feel free to reach out:

**Soumya Grandhi**  
[GitHub Profile](https://github.com/soumya-grandhi)
