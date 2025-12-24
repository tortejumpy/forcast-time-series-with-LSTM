# Time Series Forecasting with LSTM (Airline Passengers)

## 📌 Project Overview
This project demonstrates **time series forecasting** using a **Long Short-Term Memory (LSTM)** neural network to predict monthly airline passenger counts.  
The classical *Airline Passengers* dataset is used to model temporal dependencies and long-term trends in sequential data.

The goal is to show how deep learning models like LSTM outperform traditional models when handling **seasonality and time dependencies**.

---

## 📊 Dataset
- **Name:** Airline Passengers Dataset  
- **Feature Used:** Monthly passenger count  
- **Time Span:** 1949–1960  
- **Records:** 144 monthly observations  

The dataset is normalized using **MinMaxScaler** to improve LSTM convergence.

---

## 🛠️ Tech Stack
- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Scikit-learn**
- **Keras / TensorFlow**
- **LSTM Neural Networks**

---

## ⚙️ Methodology

### 1️⃣ Data Preprocessing
- Loaded CSV dataset
- Converted values to float32
- Normalized data using Min-Max Scaling
- Split into **67% training** and **33% testing** data

### 2️⃣ Sequence Creation
A sliding window technique is applied:
- Input: Passenger count at time `t`
- Output: Passenger count at time `t+1`
- Look-back window = 1

### 3️⃣ Model Architecture
- **LSTM Layer:** 4 units
- **Dense Layer:** 1 neuron (output)
- **Loss Function:** Mean Squared Error (MSE)
- **Optimizer:** Adam
- **Epochs:** 100
- **Batch Size:** 1

### 4️⃣ Model Training
The model learns temporal patterns such as:
- Seasonal trends
- Growth patterns
- Sequential dependencies

Training loss consistently decreases, indicating stable learning.

---

## 📈 Model Evaluation

Evaluation Metric:
- **Root Mean Squared Error (RMSE)**

| Dataset | RMSE |
|-------|------|
| Training | Low |
| Testing | Slightly Higher (Expected) |

The predicted values closely follow the actual trend, showing good generalization.

---

## 📉 Visualization
The final plot compares:
- Actual passenger data
- Training predictions
- Testing predictions

This visualization clearly demonstrates:
- Trend learning
- Seasonality capture
- Minimal prediction lag

---

## 🔍 Key Learnings
- LSTM effectively models sequential dependencies
- Data normalization is crucial for neural networks
- Even a simple LSTM architecture can capture strong temporal patterns
- RMSE is an effective evaluation metric for regression-based forecasting

---

## 🚀 Future Improvements
- Increase look-back window
- Add multiple LSTM layers
- Use dropout to reduce overfitting
- Compare with ARIMA and Prophet models
- Hyperparameter tuning

---

## 📂 Project Structure
```
├── airline-passengers.csv
├── lstm_time_series.ipynb
├── README.md
```

---

## 👤 Author
**Harsh Pandey**  
Aspiring Data Scientist | Machine Learning Enthusiast  

---

⭐ If you find this project helpful, feel free to star the repository!
