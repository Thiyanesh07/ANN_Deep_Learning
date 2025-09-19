# ANN Deep Learning - Breast Cancer Classification

A machine learning project implementing Artificial Neural Networks for breast cancer classification using the Wisconsin Breast Cancer dataset.

## 📊 Project Overview

This project focuses on binary classification of breast cancer tumors (malignant vs benign) using artificial neural networks. The implementation includes comprehensive data analysis, feature engineering, model training, and evaluation.

## 🗂️ Repository Structure

```
ANN_Deep_Learning/
├── Model.ipynb           # Main ANN model implementation
├── EDA_FE.ipynb         # Exploratory Data Analysis & Feature Engineering
├── Visuals.ipynb        # Data visualizations and plots
├── data (1).csv         # Wisconsin Breast Cancer dataset (569 samples)
├── ann_model.pkl        # Trained model (saved using joblib)
├── app.py              # (Empty - deployment placeholder)
├── .gitignore
├── LICENSE
└── README.md
```

## 🔬 Dataset

**Wisconsin Breast Cancer Dataset**
- **Samples**: 569 instances
- **Features**: 30 numerical features (computed from cell nuclei measurements)
- **Target**: Binary classification (M = Malignant, B = Benign)
- **Feature Categories**: 
  - Mean values (radius, texture, perimeter, area, smoothness, etc.)
  - Standard error values
  - Worst values

## 🧠 Models Implemented

### 1. Feature Selection Model
- **Algorithm**: Random Forest Classifier
- **Purpose**: Feature importance ranking and selection
- **Top Features Selected**: 13 most important features

### 2. Neural Network Model
- **Framework**: TensorFlow/Keras
- **Architecture**: 
  - Input Layer: 13 features (selected via Random Forest)
  - Hidden Layer 1: 32 neurons (ReLU activation)
  - Hidden Layer 2: 16 neurons (ReLU activation) 
  - Output Layer: 1 neuron (Sigmoid activation)
- **Preprocessing**: SMOTE for class balancing, StandardScaler for normalization
- **Training**: 50 epochs, batch size 32, 20% validation split

## 📈 Model Performance

### ANN Classification Results:
- **Test Accuracy**: 97.90%
- **Training Strategy**: 
  - Data balancing using SMOTE
  - Feature scaling with StandardScaler
  - Train-test split: 80-20

### Feature Importance (Top 5):
1. concave points_worst (19.47%)
2. perimeter_worst (10.73%)
3. radius_worst (9.79%)
4. concave points_mean (9.79%)
5. area_worst (9.74%)

## 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow/Keras** - Neural network implementation
- **Scikit-learn** - Feature selection, preprocessing, metrics
- **Pandas** - Data manipulation
- **NumPy** - Numerical computing
- **Matplotlib/Seaborn** - Data visualization
- **imbalanced-learn** - SMOTE for class balancing
- **Joblib** - Model serialization

## 🚀 Getting Started

### Prerequisites
```bash
pip install tensorflow pandas numpy scikit-learn matplotlib seaborn imbalanced-learn joblib
```

### Running the Project

1. **Data Analysis**: Open and run `EDA_FE.ipynb`
   - Explore dataset characteristics
   - Perform data cleaning and feature engineering

2. **Model Training**: Open and run `Model.ipynb`
   - Feature selection using Random Forest
   - ANN model training and evaluation
   - Model saving

3. **Visualizations**: Open `Visuals.ipynb`
   - View data distributions and model performance plots

## 📋 Key Implementation Details

### Data Preprocessing:
- Removal of unnecessary columns (id, unnamed columns)
- Binary encoding of target variable (M=1, B=0)
- Class balancing using SMOTE
- Feature scaling using StandardScaler

### Model Training Process:
1. Feature importance analysis using Random Forest
2. Selection of top 13 features
3. Data balancing and scaling
4. ANN architecture design and compilation
5. Training with validation monitoring
6. Model evaluation and metrics calculation

## 📊 Model Evaluation

The model includes comprehensive evaluation:
- **Confusion Matrix**: Visual representation of classification results
- **Classification Report**: Precision, recall, F1-score for both classes
- **Training History**: Accuracy and loss curves over epochs
- **Feature Importance Analysis**: Understanding which features contribute most to predictions

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Contact

**Thiyanesh** - [@Thiyanesh07](https://github.com/Thiyanesh07)

Project Link: [https://github.com/Thiyanesh07/ANN_Deep_Learning](https://github.com/Thiyanesh07/ANN_Deep_Learning)

---

⭐ If you found this project helpful, please consider giving it a star!
