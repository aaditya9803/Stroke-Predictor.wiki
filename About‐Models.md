##

## Support Vector Machine


### Cross-fold Method

```
_       precision   recall   f1-score   support
Fold 1:
   0       0.79      0.71      0.75       502
   1       0.73      0.81      0.77       494
Fold 2:
   0       0.75      0.70      0.72       488
   1       0.73      0.77      0.75       508            
Fold 3:   
   0       0.82      0.67      0.74       509
   1       0.71      0.85      0.77       487
Fold 4:
   0       0.78      0.70      0.74       506
   1       0.72      0.80      0.76       490
Fold 5:
   0       0.79      0.71      0.75       485
   1       0.75      0.82      0.78       511
```

```
Average F1-score across 5 folds: 0.7530
Average Accuracy across 5 folds: 0.7538
Average Precision across 5 folds: 0.7577
Average Recall across 5 folds: 0.7538
```

### Test-Train Split Method


```
Final Model Accuracy: 0.7590
Final Model Precision: 0.7625
Final Model Recall: 0.7590
Final Model F1-score: 0.7584
Final Model Confusion Matrix:
                    [[353 148]
                    [ 92 403]]
```


## XGBoost Model


Note: Since the XGBoost Model seemed promising, it is primarily used in this project


### Cross Fold Method

```
_      precision   recall   f1-score   support
Fold 1:
   0       0.94      0.89      0.92       502
   1       0.90      0.94      0.92       494
Fold 2:
   0       0.93      0.93      0.93       488
   1       0.93      0.93      0.93       508
Fold 3:
   0       0.95      0.86      0.91       509
   1       0.87      0.95      0.91       487
Fold 4:
   0       0.94      0.87      0.90       506
   1       0.87      0.94      0.91       490
Fold 5:
   0       0.95      0.91      0.93       485
   1       0.92      0.95      0.94       511
```

```
Average F1-score across 5 folds: 0.9188
Average Accuracy across 5 folds: 0.9189
Average Precision across 5 folds: 0.9205
Average Precision across 5 folds: 0.9189
```


### Test-Train Split Method

```
Model Accuracy: 0.9227
Model Precision: 0.9233
Model Recall: 0.9227
Model F1-score: 0.9227
Model Confusion Matrix:
                [[453  48]
                [ 29 466]]
```

Note: As the results with Cross Fold Method looked good, the whole dataframe was used to train the Final Model


### Testing the Final model with half of the dataset

```
Accuracy: 0.9959839357429718
Precision: 0.9959852053301071
Recall: 0.9959839357429718
F1-score: 0.9959839279700243
Confusion Matrix:
[[1237    6]
[   4 1243]]
```
Note: Since the final model was trained on whole dataframe, higher values on performance report means the data is already seen which doesn't implies that the model is overfitting


### Testing the Final model with only Stroke dataset (Where stroke==1)

```
Accuracy: 0.9718875502008032
Precision: 1.0
Recall: 0.9718875502008032
F1-score: 0.9857433808553971
Confusion Matrix:
[[  0   0]
[  7 242]]
```
Note: Since the final model was trained on whole dataframe, higher values on performance report means the data is already seen which doesn't implies that the model is overfitting



## Effects of Fake Data on Model Performance

Approach: Dataframe made with fake data was merged to the orginal dataframe


### Cross Fold Method with XGBoost


```
_      precision   recall   f1-score   support
Fold 1:
   0       0.95      0.99      0.97      1162
   1       0.13      0.03      0.05        60
Fold 2:
   0       0.96      0.99      0.98      1177
   1       0.08      0.02      0.03        45
Fold 3:
   0       0.94      0.99      0.97      1150
   1       0.28      0.07      0.11        72
Fold 4:
   0       0.95      0.99      0.97      1162
   1       0.24      0.07      0.10        60
Fold 5:
   0       0.95      0.99      0.97      1157
   1       0.42      0.08      0.13        65
```

**Effect of fake data**: It can be seen that the model performance for class 1 is significantly less


```
Average F1-score across 5 folds: 0.9275
Average Accuracy across 5 folds: 0.9439
Average Precision across 5 folds: 0.9176
Average Precision across 5 folds: 0.9439
```


Since 'class 1' is insignificant, Average Model Performance is dominated by 'class 0'


### Test Train Split Method with XGBoost


```
Final Model Accuracy: 0.9427
Final Model Precision: 0.9155
Final Model Recall: 0.9427
Final Model F1-score: 0.9235
Final Model Confusion Matrix:
[[1148    8]
[  62    4]]
```


**Effect of fake data**: Even though the Acurracy, Precision, Recall, and F1 scores are dominated by the results of class 0, the actual effect can be seen on Confusion Matrix where 62 of 'class 1' out of 66 were classified as False Negative. While True Negative is just 4.
