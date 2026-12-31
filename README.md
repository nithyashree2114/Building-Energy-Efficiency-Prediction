# Building Energy Efficiency Prediction

1. Introduction

This project is about predicting the heating and cooling loads of a building using machine learning.
Different building features, such as surface area, wall area, roof area and height, can affect the amount of energy needed for heating and cooling. In this project, I used these features to train machine learning models and predict the energy requirements of buildings.

2. Objective

The main aim of this project is to predict the heating and cooling loads of a building based on its design features. I also wanted to understand which building features have a greater influence on the predictions.

3. Dataset

I used the Energy Efficiency Dataset from the UCI Machine Learning Repository.
Dataset Link: https://archive.ics.uci.edu/dataset/242/energy+efficiency
The dataset contains 768 building samples, 8 input features and 2 output variables.

Input Features:
- X1 – Relative Compactness
- X2 – Surface Area
- X3 – Wall Area
- X4 – Roof Area
- X5 – Overall Height
- X6 – Orientation
- X7 – Glazing Area
- X8 – Glazing Area Distribution

Output Variables:
- Y1 – Heating Load
- Y2 – Cooling Load

4. Tools Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

5. Steps Followed

Part 1 – Data Processing
First, I loaded the dataset and checked its rows, columns and data types. I also checked for missing values, duplicate records and possible outliers.

Part 2 – Data Analysis and Insights
I used histograms to understand the distribution of the data. I also created a correlation heatmap and scatter plots to study how the building features are related to heating and cooling loads. Boxplots were used to examine the data spread and possible outliers.

Part 3 – Model Training
I trained two machine learning models: Linear Regression and Decision Tree Regression. I divided the dataset into training and testing data and compared both models using different evaluation metrics.

Part 4 – Inference and Evaluation
After comparing the models, I selected Decision Tree Regression because it gave better results on the testing data. I then compared the actual and predicted heating and cooling loads using scatter plots.

Part 5 – Feature Importance and Deployment
I checked the importance of different building features using the Decision Tree model. I also saved the trained model and loaded it again to test predictions for a new building configuration.

6. Results

The two models were compared using MAE, MSE, RMSE and R² score.

| Metric   | Linear Regression | Decision Tree |
| MAE      | 2.1887            | 0.8362        |
| MSE      | 9.5233            | 2.8689        |
| RMSE     | 3.0860            | 1.6938        |
| R² Score | 0.9027            | 0.9693        |

From the results, Decision Tree Regression performed better than Linear Regression. It had lower error values and a higher R² score.

7. Conclusion

Through this project, I learned how to use machine learning to predict the heating and cooling loads of buildings. I also understood how different building features are related to energy requirements.
After comparing the two models, I found that Decision Tree Regression gave better predictions for this dataset. I also learned how to check feature importance, save a trained model and use it to make new predictions.

8. Project Files

- `energy_efficiency_Final(1).ipynb` – Notebook containing the project code and analysis.
- `ENB2012_data.xlsx` – Dataset used in the project.
- `energy_efficiency_model(2).pkl` – Saved machine learning model.
- `README.md` – Project description and documentation.

9. Model File
The trained model is saved in a .pkl file. I used Joblib to save the model so that it can be loaded and used to predict the heating and cooling loads of new buildings.
