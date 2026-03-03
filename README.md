# Crop-Yield-Prediction-using-ML
A Machine Learning–based agriculture project that predicts crop yield using factors like rainfall, temperature, soil nutrients, and fertilizer usage. It analyzes historical data, trains ML models, and provides accurate yield forecasts to help farmers improve productivity and make data-driven decisions.

 Machine Learning Algorithms:-
1)Linear Regression:
LinearRegression() → creates model
fit() → trains model using training data
Used to learn relationship and make predictions

.print("LINEAR REGRESSION")
Prints the model name

.mean_squared_error(y_test, y_pred_lr)
Calculates MSE (Mean Squared Error)
Finds average of squared differences between actual and predicted values
Lower value = better model

.r2_score(y_test, y_pred_lr)
Calculates R² Score (Accuracy measure)
Shows how well model explains the data
Range:
1 → perfect fit
0 → poor fit
Higher value = better model

.mean_absolute_error(y_test, y_pred_lr)
Calculates MAE (Mean Absolute Error)
Average of absolute differences
Lower value = better model

.math.sqrt(mean_squared_error(...))
Calculates RMSE (Root Mean Squared Error)
Square root of MSE
Same unit as output variable
Lower value = better performance

Used to evaluate Linear Regression performance-
MSE → average squared error
R² → accuracy of model
MAE → average absolute error
RMSE → square root of MSE (real error scale)

