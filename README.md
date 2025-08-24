# Credit Card Fraud Detection

A machine learning project that detects fraudulent credit card transactions using logistic regression and provides a Streamlit web interface for real-time predictions.

## Features

- **Machine Learning Model**: Logistic Regression classifier trained on balanced credit card transaction data
- **Web Interface**: Streamlit app for easy interaction and real-time fraud detection
- **Data Preprocessing**: Automatic handling of imbalanced datasets through undersampling
- **Model Evaluation**: Built-in accuracy metrics for both training and test sets

## Project Structure

```
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
├── .gitignore           # Git ignore rules
└── archive/             # Data directory (not included in repo)
    └── creditcard.csv   # Credit card transaction dataset
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/SomsubhroChakrabarti/Credit-Card-Fraud-Detection.git
cd Credit-Card-Fraud-Detection
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download the dataset:
   - The credit card dataset is not included in this repository due to size limitations
   - You can download it from [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
   - Place the `creditcard.csv` file in the project root directory

## Usage

Run the Streamlit application:
```bash
streamlit run app.py
```

The app will open in your browser where you can:
1. Enter credit card transaction features (comma-separated values)
2. Click "Submit" to get fraud detection results
3. View whether the transaction is classified as legitimate or fraudulent

## Model Details

- **Algorithm**: Logistic Regression
- **Data Balancing**: Undersampling of legitimate transactions to match fraud count
- **Train/Test Split**: 80/20 with stratification
- **Features**: 28 anonymized features (V1-V28) plus amount and time

## Requirements

- Python 3.7+
- pandas
- numpy
- scikit-learn
- streamlit

## Dataset Information

The model uses the Credit Card Fraud Detection dataset which contains:
- 284,807 transactions
- 492 fraudulent transactions (0.172% of total)
- 28 anonymized features (V1-V28)
- Transaction amount and time

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE).
