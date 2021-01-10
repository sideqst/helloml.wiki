# Choosing a Model

HelloML currently supports 3 models which are typically used for categorical prediction. You can define which model to use by running one of the following lines of code:
```python
mymodel = HelloModel('Logistic Regression')
mymodel = HelloModel('Decision Tree')
mymodel = HelloModel('K-Nearest Neighbours')
```

Upon initialisation, the requirements of the model will be displayed. To avoid errors, any data fed to these models should meet the requirements.

These are based on the default `sklearn.linear_model.LogisticRegression`, `sklearn.tree.DecisionTreeClassifier` and `sklearn.neighbors.KNeighborsClassifier` models.

# Tuning the Model's Parameters

Tuning model parameters can help with model performance. 

In the current version of HelloML, you can only tune 1 parameter for 1 model: the number of neighbours considered by the K-Nearest Neighbours model. This should be done before training. Otherwise, the trained model will be overriden.

For example, the model can be set to consider 3 nearest neighbours like so:
```python
mymodel.set_neighbours(3)
```

The method `set_neighbours` is only useable when the model previously initialised was the K-Nearest Neighbours model. If this method is not used, by default, 5 neighbours will be considered.

# Training the Model

You can train your model using the following:
```python
mymodel.train(mydata)
```
where `mydata` can be any `HelloDataset` object with data loaded. The data must meet the requirements.

# Testing the Model

You can test your model's performance on the loaded dataset with the following:
```python
mymodel.test(mydata)
```
This will give you a quick idea of your model's performance by outputting its accuracy score (the % of predictions that were correct out of all predictions). Note that HelloML does not currently support outputting precision, recall, or the F<sub>1</sub> score (the harmonic mean of both precision and recall).

If you would like to change the dataset used for testing, simply load a different CSV file using 
```python
mydata.load('path/to_your/data.csv')
```
then re-run your engineering and cleaning code. Then, skip the training step and run the `test` method. 

Importantly, you do not want to re-run model training as this will train on your testing data. Usually, we do not want the model to train and test on the same data. This would allow the model to "cheat" by learning patterns specific to the testing data. We want the model to learn and perform well on unseen data, therefore it's better to ensure that the testing data is not included in the training data.