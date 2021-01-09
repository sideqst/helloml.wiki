# HelloML Documentation

HelloML makes it easy, fast, and intuitive to do Machine Learning (ML). This documentation explains how to use HelloML's intuitive classes and methods, which are wrappers for functions in Python libraries `pandas` and `scikit-learn`.

## Installation

To install HelloML, run the following command on your machine's command line application:
```
pip install -i https://test.pypi.org/simple/ helloml-sideqst
```

Alternatively, you can clone this repository, navigate to the repository's main directory, and run the following command:
```
python setup.py install --user
```

You can now use HelloML from any Python script on your machine by importing it:
```python
from helloml import HelloDataset, HelloModel
```

## Loading a Dataset
First, we need to use the `HelloML` class to initialise the dataset object.

```python
from helloml import HelloDataset, HelloModel

mydata = HelloDataset()
```

We then tell the object where to find and load the desired dataset. Currently, only paths to CSV files are supported.
```
mydata.load('path/to_your/data.csv')
```

Using this class, we can perform a set of dataset operations.

## Explore a Dataset
We can take a look into the dataset by running:
```python
mydata.explore()
```

This will give us a summary of the dataset properties, and the names and properties of each column (i.e. feature). The function is based on Python library `pandas-profiling`.

## Feature Engineering
HelloML supports performing 4 arithmetic operations on features in the dataset: addiction, subtraction, multiplication, and division. In each case, you must use unique features in the operation (features cannot be repeated). In all cases, features are referred to using their name in the dataset. They are case-sensitive (lowercase and uppercase letters are treated as different from each other), and should be input as strings.

### Summing features
Sum any number of unique features using:
```python
mydata.sum_feature('new_feature_name', feature_list=['Feature1', 'Feature2'])
```
Where `'new_feature_name'` is a string that will be used as the name for the feature, and `['Feature1', 'Feature2']` is a list of strings. These strings should represent unique columns present in the dataset. You can do this on more features like so:
```python
mydata.sum_feature('new_feature_name', feature_list=['Feature1', 'Feature2', 'Feature3', 'Feature4'])
```

### Subtracting features
To subtract one feature from another, run:
```python
mydata.subtract_feature('new_feature_name', 'Feature1', 'Feature2')
```
`Feature2` will be subtracted from `Feature1`.

### Multiplying features
Any number of unique features can be multiplied.
```python
mydata.multiply_feature('new_feature_name', feature_list=['Feature1', 'Feature2'])
```

### Dividing features
To divide one feature from another, run:
```python
mydata.divide_feature('new_feature_name', 'FeatureAtNumerator', 'FeatureAtDenominator')
```

Note that the features involved in the operation will not be modified or removed. If you wish to remove them, please drop them (see the "Data Cleaning" section).

## Data Cleaning
### Converting features from numerical to categorical features
Some ML models can only take numerical features as input. One way to use categorical variables in such ML models is to convert the variables to dummy variables. You can convert any number of categorical variables to dummy variables like so:
```python
mydata.convert_to_numerical(['Feature1', 'Feature2', 'Feature3'])
```
where `'Feature1'`, `'Feature2'` and `'Feature3'` are the names of features to convert.

### Dropping features
For features you do not want to use for prediction, or problematic features (e.g. containing many missing values), you can drop them using `drop_feature`:
```python
mydata.drop_feature(['Feature1', 'Feature2', 'Feature3'])
```
where `'Feature1'`, `'Feature2'` and `'Feature3'` are the names of the features you want to drop.

## Prepare the Data for Prediction
To train any model for a prediction task, you need to decide which feature the model is supposed to learn how to predict. You can do so as follows:
```python
mydata.set_target_feature('FeatureToPredict')
```
This step additionally scales all numerical features that will be used for prediction (not the target feature). Scaling is done using `sklearn.preprocessing.RobustScaler`.

## Choosing a Model
HelloML currently supports 3 models which are typically used for categorical prediction. You can define which model to use by running one of the following lines of code:
```python
mymodel = HelloModel('Logistic Regression')
mymodel = HelloModel('Decision Tree')
mymodel = HelloModel('K-Nearest Neighbours')
```
# Train on loaded dataset
You can train your model to learn from the loaded dataset with the following:
```python
mymodel.train(data)
```

# Test on loaded dataset
You can test your model's performance on the loaded dataset with the following:
```python
mymodel.test(data)
```
This will give you a quick idea of your model's performance by outputting its accuracy score (the % of predictions that were correct out of all predictions). Note that this is not precision, recall, or the F<sub>1</sub> score (the harmonic mean of both precision and recall).

If you would like to change the dataset used for testing, simply load a different CSV file using `mydata.load('path/to_your/data.csv')`, then re-run your engineering and cleaning code. Then, skip the training step and go directly to running the test. 

Importantly, you do not want to re-run model training as this will train on your testing data. Usually, we do not want the model to have seen the data we are testing on, as this allows the model to "cheat" by learning patterns in only the testing data, instead of meaningful patterns that are useful even in predictions on unseen data.