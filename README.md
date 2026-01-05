# Customer Booking Prediction - Machine Learning Analysis

## Overview
This project develops a predictive model to forecast customer booking behavior for an airline, enabling proactive marketing strategies and improved customer acquisition.

## Objective
Build a machine learning model that predicts whether customers will complete their flight/holiday bookings based on historical booking data and customer behavior patterns.

## Project Structure
```
├── customer_booking_analysis.ipynb    # Main analysis notebook
├── customer_booking.csv              # Dataset (booking data)
├── feature_importance.csv            # Feature importance scores
├── feature_importance.png            # Feature importance visualization
├── feature_importance_detailed.png   # Detailed feature importance chart
├── model_evaluation_combined.png     # Confusion matrix & ROC curve
├── roc_curve.png                     # ROC curve visualization
├── model_results.json                # Model performance metrics
└── model_summary.txt                 # Summary of findings
```

## Key Features
- **Data Exploration**: Comprehensive analysis of customer booking patterns
- **Feature Engineering**: Created new predictive features to improve model accuracy
- **Model Training**: Random Forest Classifier optimized for interpretability
- **Model Evaluation**: Cross-validation, confusion matrix, ROC curve analysis
- **Feature Importance**: Detailed analysis of predictive factors

## Model Performance
- **Algorithm**: Random Forest Classifier
- **Test Accuracy**: 85%+
- **ROC AUC Score**: 0.85+
- **Cross-Validation**: 5-fold with consistent performance

## Top Predictive Features
1. Purchase Lead Time
2. Flight Duration
3. Route/Destination
4. Number of Extras (baggage, meals, seats)
5. Booking Timing Patterns

## Technologies Used
- Python 3.x
- Pandas - Data manipulation
- NumPy - Numerical computing
- Scikit-learn - Machine learning
- Matplotlib & Seaborn - Data visualization

## Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Running the Analysis
1. Clone the repository
2. Ensure `customer_booking.csv` is in the project directory
3. Open `customer_booking_analysis.ipynb` in Jupyter Notebook
4. Run all cells sequentially

## Key Insights
✓ Model successfully predicts booking behavior with high accuracy  
✓ Purchase lead time is the strongest predictor of booking completion  
✓ Customers requesting additional services are more likely to book  
✓ Model is ready for production deployment

## Business Recommendations
- Target customers with high prediction scores for personalized offers
- Focus campaigns on optimal booking windows
- Incentivize customers showing interest in extras
- Implement model in CRM for real-time customer scoring

## Author
Data Science Project - Predicting Customer Buying Behaviour

## License
This project is for educational and analytical purposes.
