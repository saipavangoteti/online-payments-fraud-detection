# 🛡️ Online Payments Fraud Detection Using Machine Learning

## 📖 Project Description

Online Payments Fraud Detection using Machine Learning is a proactive system designed to identify and prevent fraudulent online transactions. By analyzing historical transaction data, user behavior, transaction amount, location, and device information, the system detects suspicious activity in real time and prevents financial loss.

## 🎯 Project Objectives

By the end of this project, you will understand:
- Fundamental ML concepts
- Data preprocessing & visualization
- Handling categorical and numerical features
- Building and comparing ML models
- Hyperparameter tuning
- Performance evaluation
- Model deployment using Flask
- Creating a working web interface

## 🧠 Scenarios Covered

### Scenario 1: Real-Time Fraud Monitoring
- Monitor transactions continuously
- Analyze transaction amount, location, device information, and user behavior
- Flag suspicious transactions instantly

### Scenario 2: Fraudulent Account Detection
- Detect unusual login times
- Multiple failed login attempts
- Sudden change in spending patterns
- Block suspicious accounts

### Scenario 3: Adaptive Fraud Prevention
- Continuously learn from new data
- Improve detection over time
- Adapt to new fraud techniques

## 🏗 Technical Architecture

```
User Input (Web UI)
        ↓
Flask Backend
        ↓
Saved ML Model (payments.pkl)
        ↓
Prediction (Fraud / Not Fraud)
        ↓
Result Displayed on Web Page
```

## 🛠 Pre-Requisites

### Software
- Anaconda Navigator or Python 3.8+
- Git

### Required Python Packages
```bash
pip install flask
pip install numpy
pip install pandas
pip install scikit-learn
pip install matplotlib
pip install seaborn
pip install scipy
pip install pickle-mixin
pip install jupyter
```

Or install all at once:
```bash
pip install -r requirements.txt
```

## 📊 Dataset Information

- **Dataset Name**: PS_20174392719_1491204439457_logs.csv
- **Source**: Kaggle
- **Dataset Link**: https://www.kaggle.com/datasets/rupakroy/online-payments-fraud-detection-dataset

## 🔎 Data Processing Steps

### 1️⃣ Data Collection
- Download dataset from Kaggle
- Place in `data/` directory

### 2️⃣ Data Preprocessing
- Remove unnecessary columns (`nameOrig`, `nameDest`, `isFlaggedFraud`)
- Check null values using `df.isnull().sum()`
- Handle categorical values using LabelEncoder
- Convert: 0 → Not Fraud, 1 → Fraud

### 3️⃣ Visualization & Analysis

#### Correlation Analysis
- Use `df.corr()`
- Heatmap visualization

#### Univariate Analysis
- Histogram
- Countplot
- Boxplot
- Value counts
- Distribution plots

#### Bivariate Analysis
- Jointplot
- Countplot (with hue)
- Boxplot vs Target
- Violinplot vs Target

#### Descriptive Analysis
- Use `df.describe()` and `df.info()`

### 🚫 Handling Outliers
- Use boxplot
- Transformation plots

## 🤖 Model Building

### Data Split
```python
train_test_split(x, y, test_size=0.2, random_state=42)
```

### Models Used
1. **Random Forest Classifier**
2. **Decision Tree Classifier**
3. **Extra Trees Classifier**
4. **Support Vector Machine (SVC)**

### Model Comparison
- Compare accuracy
- Use confusion matrix
- Use classification report
- Use cross validation (cv=5)

### Best Model
- **Support Vector Classifier (SVC)**
- **Accuracy: 79%**

## 💾 Model Saving
```python
pickle.dump(model, open('payments.pkl', 'wb'))
```

## 🌐 Flask Application

### Project Structure
```
online_payments_fraud_detection_project/
│
├── data/
│   └── PS_20174392719_1491204439457_logs.csv
│
├── flask/
│   ├── templates/
│   │   ├── home.html
│   │   ├── predict.html
│   │   └── submit.html
│   ├── app.py
│   └── payments.pkl
│
├── training/
│   ├── ONLINE PAYMENTS FRAUD DETECTION.ipynb
│   └── payments.pkl
│
├── training_ibm/
│   └── online payments fraud prediction using ibm.ipynb
│
├── requirements.txt
└── README.md
```

### Flask Routing

#### Home Page
```python
@app.route('/')
def home():
    return render_template('home.html')
```

#### Prediction Page
```python
@app.route('/predict_page')
def predict_page():
    return render_template('predict.html')
```

#### Prediction Route
```python
@app.route('/predict', methods=['POST'])
def predict():
    features = [float(x) for x in request.form.values()]
    prediction = model.predict([features])
```

### Run App
```bash
python app.py
```

Access at: http://127.0.0.1:5000/

## 📊 Output Examples

### Fraud Transaction ⚠
- High-risk transaction detected
- Immediate alert generated
- Additional verification required

### Not a Fraud Transaction ✅
- Transaction appears legitimate
- Normal processing continues
- Standard monitoring applies

## 🎓 Learning Outcomes

✅ **Data preprocessing** - Clean and prepare data for ML models  
✅ **Visualization** - Create insightful plots and charts  
✅ **Model comparison** - Evaluate multiple algorithms  
✅ **Hyperparameter tuning** - Optimize model performance  
✅ **Flask deployment** - Build web applications  
✅ **End-to-end ML application development** - Complete pipeline

## 🚀 Final System Capabilities

✔ Real-time fraud prediction  
✔ Model comparison and selection  
✔ 79% accuracy rate  
✔ Modern web-based UI  
✔ Deployable system  
✔ Comprehensive documentation  
✔ Training notebooks included  

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd online_payments_fraud_detection_project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Flask application**
   ```bash
   python app.py
   ```

4. **Open your browser**
   Navigate to http://127.0.0.1:5000/

## 📚 Training and Development

### For Training the Model
1. Open `training/ONLINE PAYMENTS FRAUD DETECTION.ipynb` in Jupyter
2. Run all cells to train the model
3. The trained model will be saved as `payments.pkl`

### For IBM Watson Studio
1. Use `training_ibm/online payments fraud prediction using ibm.ipynb`
2. Follow the IBM Cloud deployment instructions
3. Deploy to IBM Watson Machine Learning

## 🔧 Features

### Web Interface
- **Modern, responsive design** with gradient backgrounds
- **Real-time predictions** with visual feedback
- **User-friendly forms** with proper validation
- **Animated results** with clear fraud/not-fraud indicators

### Model Features
- **Multiple ML algorithms** compared
- **Feature engineering** for better accuracy
- **Comprehensive evaluation** metrics
- **Cross-validation** for robust performance

### Technical Features
- **RESTful API** endpoints
- **Scalable architecture**
- **Easy deployment**
- **Comprehensive logging**

## 📈 Performance Metrics

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|---------|----------|
| Random Forest | 0.78 | 0.82 | 0.75 | 0.78 |
| Decision Tree | 0.76 | 0.79 | 0.73 | 0.76 |
| Extra Trees | 0.77 | 0.80 | 0.74 | 0.77 |
| **SVC** | **0.79** | **0.83** | **0.76** | **0.79** |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Kaggle for providing the dataset
- Scikit-learn for ML algorithms
- Flask for web framework
- IBM Watson Studio for cloud platform

## 📞 Contact

For questions or support, please open an issue in the repository.

---

**⚡ Built with passion for fraud detection and financial security**
