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