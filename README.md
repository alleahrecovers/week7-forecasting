# Alleah MacSteves

# Week 8 — Quantitative AI Capstone

## Model Performance Results

| Model                                        | Test MAE |
| -------------------------------------------- | -------: |
| Neural Network (32,16) with weekdays         |     6.44 |
| Larger Neural Network (128,64) with weekdays |     6.50 |
| Linear Regression with weekdays              |     6.59 |
| Seasonal Naive Baseline                      |     8.99 |
| Naive Baseline                               |    14.25 |
| Neural Network (32,16) without weekdays      |    14.53 |
| Linear Regression using time only            |    14.58 |
| Average Baseline                             |    28.59 |

## Part 4.1 — Best Model

The neural network performed slightly better than the other models, with a test MAE of 6.44. However, linear regression with weekday information performed almost as well, with an MAE of 6.59. The difference between the two models was very small, which shows that a more complex model does not always provide a major improvement.

## Part 4.2 — What I Learned About Features

The weekday features made a big difference in the model's performance. The neural network with weekday information had an MAE of 6.44, compared to 14.53 when it only used the day number. This showed me that providing useful information to a model can matter more than simply making the model larger. It is important to understand the data and choose helpful features before increasing model complexity.

## Part 4.3 — When I Would Use a Neural Network

I would choose a neural network when working with data that has complicated patterns or relationships that a simpler model might have difficulty recognizing. Neural networks can be useful when there are many different features that influence the outcome. However, this forecasting project showed me that a more complicated model is not always better. The linear regression model performed almost as well as the neural network once weekday information was included. The biggest difference came from giving the models useful information rather than making the network bigger. I would consider using a neural network when the problem requires it, but I would always compare it with simpler models first to see if the extra complexity is actually worth it.

