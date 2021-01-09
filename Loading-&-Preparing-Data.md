# Loading a Dataset

Almost everything in Python is an object, with its own properties and methods (i.e. functions). A class is like a "blueprint" for creating objects. An object in Python is an instance of a class. In HelloML, we create a class for datasets so that it is easy to store data, and perform common dataset operations.

First, we need to use the `HelloML` class to initialise the dataset object. We call it `mydata` here, but feel free to assign any name you like. 

```python
from helloml import HelloDataset, HelloModel

mydata = HelloDataset()
```

We then need to tell the object where to find the desired dataset, so that it can be loaded (i.e. saved in the machine's RAM for future use).
```python
mydata.load('path/to_your/data.csv')
```

Currently, only paths to CSV files are supported, and we recommending using this library on structured datasets (i.e. tabular data).

Now that our data is loaded, we can start engineering and cleaning the data in preparation for prediction.

# Exploring the Dataset
We can take a look into the dataset by running:
```python
mydata.explore()
```

This will give us a summary of the dataset properties, and the names and properties of each column (i.e. feature). The function is based on Python library `pandas-profiling`.

# Feature Engineering
HelloML supports performing 4 arithmetic operations on features in the dataset: addiction, subtraction, multiplication, and division. In each case, you must use unique features in the operation (features cannot be repeated). In all cases, features are referred to using their name in the dataset. They are case-sensitive (lowercase and uppercase letters are treated as different from each other), and should be input as strings.

## Summing features

Sum any number of unique features using:
```python
mydata.sum_feature('new_feature_name', feature_list=['Feature1', 'Feature2'])
```
Where `new_feature_name` is the name that will be assigned to the new feature, and `Feature1` and `Feature2` etc. are the names of the features you want to sum. You can do this on more features like so:
```python
mydata.sum_feature('new_feature_name', feature_list=['Feature1', 'Feature2', 'Feature3', 'Feature4'])
```

## Subtracting features

To subtract one feature from another, run:
```python
mydata.subtract_feature('new_feature_name', 'Feature1', 'Feature2')
```
`Feature2` will be subtracted from `Feature1`.

## Multiplying features
Any number of unique features can be multiplied.
```python
mydata.multiply_feature('new_feature_name', feature_list=['Feature1', 'Feature2'])
```

## Dividing features

To divide one feature from another, run:
```python
mydata.divide_feature('new_feature_name', 'FeatureAtNumerator', 'FeatureAtDenominator')
```

Note that the features involved in the operation will not be modified or removed. If you wish to remove them, please drop them (see the "Data Cleaning" section).

# Data Cleaning

## Converting features from numerical to categorical

Some ML models can only take numerical features as input. One way to use categorical variables in such ML models is to convert the variables to dummy variables. You can convert any number of categorical variables to dummy variables like so:
```python
mydata.convert_to_numerical(['Feature1', 'Feature2', 'Feature3'])
```
where `Feature1`, `Feature2` and `Feature3` are the names of features to convert.

## Dropping features

For features you do not want to use for prediction, or problematic features (e.g. containing many missing values), you can drop them using `drop_feature`:
```python
mydata.drop_feature(['Feature1', 'Feature2', 'Feature3'])
```
where `Feature1`, `Feature2` and `Feature3` are the names of the features you want to drop.

# Preparing the Data for Prediction

To train any model for a prediction task, you need to decide which feature the model is supposed to learn how to predict. You can do so as follows:
```python
mydata.set_target_feature('FeatureToPredict')
```
This step additionally scales all numerical features that will be used for prediction (not the target feature). Scaling is achieved using `sklearn.preprocessing.RobustScaler`.

Now your data is loaded and ready for prediction. This should be done in the same way for training data and testing data so that the model always receives the type of input it expects.

The next task is to prepare, train, and test an ML model.