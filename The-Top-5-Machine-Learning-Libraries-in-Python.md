Python is an easy to learn, powerful programming language. It has efficient high-level data structures and a simple but effective approach to object-oriented programming. Python’s elegant syntax and dynamic typing, together with its interpreted nature, make it an ideal language for scripting and rapid application development in many areas on most platforms.

# Lesson 1: Intro to pandas data structures
Our first top 5 Library is Pandas. Pandas is an open source Python library for data analysis. Pandas makes Python great for analysis.

````
# Let's bring in pandas
import pandas as pd
````

We can import the entire library but that's often not the Pythonic way.

In the code below we are using the from keyword to only import what we need.

Interstingly, in most tutorials all of pandas is imported.
````
from pandas import DataFrame
````
At the very basic level, Pandas objects can be thought of as enhanced versions of NumPy structured arrays in which the rows and columns are identified with labels rather than simple integer indices.

There are three core Pandas data structures. They are:

**Series** - A pandas Series is a one-dimensional array of indexed data.

**Dataframe** - The DataFrame can be thought of either as a generalization of a NumPy array, or as a specialization of a Python dictionary.

**Index** - This Index object is an interesting structure in itself, and it can be thought of as an ordered set.

````
# Let's create a series
# A series is a one dimensional array like object. 
​
s = pd.Series([3,5,5,9,6])
s
[ ]

s.head()
````

**Methods end with parentheses, while attributes don't:**

So head() in the exmple above is a method.

Let's read some tabular data into our workspace using pandas.

When you hear the word tabular data think excel spreadsheet.

Let's read some data into a table and manipulate that data

````

ufo = pd.read_table('http://bit.ly/uforeports', sep=',')
[ ]

ufo.head(10)
[ ]

ufo['State']
[ ]

ufo['Location'] = ufo.City + ', ' + ufo.State
ufo.head()
[ ]

ufo.describe()
[ ]

ufo.shape
[ ]

ufo.dtypes
[ ]

ufo.columns
[ ]

ufo = pd.read_table('http://bit.ly/uforeports', sep=',')
ufo.head() 
[ ]

ufo.drop('Colors Reported', axis=1, inplace=True)
ufo.head()
[ ]

ufo.drop(['State','Time'], axis=1, inplace=True)
ufo.head()
[ ]

ufo = pd.read_table('http://bit.ly/uforeports', sep=',')
ufo.head()
[ ]

ufo.State.sort_values(ascending=False).head(25)
[ ]

ufo.sort_values('City').head()
[ ]

ufo.sort_values(['City','State']).head(25)
````
# Lesson 2: Intro to NumPy
Our Second top 5 Library is NumPy. NumPY is a package that provides support for multi-dimensional arrays and matrices, along with mathematical functions to operate on them. NumPy is short for Numerical Python.

Numpy is an open source library for Scientific Computing in python. It provides support for multi-dimensional arrays and matrices, along with efficient mathematical functions for operating on these arrays.

An array is a ordered list/ sequenced collection of elements with same datatype, just group of similar data.

**Comments**

The Python comment character is '#': anything after '#' on the line is ignored by the Python interpreter. .

Multi-line strings can be used within code blocks to provide multi-line comments.

Multi-line strings are delimited by pairs of triple quotes (''' or """). Any newlines in the string will be represented as '\n' characters in the string.

Keep in mind I've left out most of the comments in the code for the course. You should be able to commen the code after you run the cell. If you can't find the answer then use Google.
````
[ ]

import numpy as np
x = np.array([1,2,3,4,5])
x
[ ]

type(x)
[ ]

x.ndim
[ ]

x.shape
[ ]

len(x)
[ ]

x.size
[ ]

x.dtype
[ ]

x
````
Accessing an array is pretty much straight forward. We access a specific location in the table by referring to its row and column inside square braces.
````
[ ]

x[0,]
[ ]

x[4,]
In the example below we are asking Python to give us everything up to the number 3 in our array.

[ ]

x[:3]
````
Let's save and then load the saved array.

Note: Don't forget we save to our default directory.
````
[ ]

np.save('x', a)
[ ]

np.load("x.npy")
````
# Lesson 3: Intro to SciKit-Learn
## What is scikit-learn?

Scikit-learn provides a range of supervised and unsupervised learning algorithms via a consistent interface in Python.

The library is focused on modeling data. It is not focused on loading, manipulating and summarizing data. For these features, refer to NumPy and Pandas.

* Machine Learning Steps

* Define Problem

* Prepare Data

* Evaluate Algorithms

* Improve Results

* Present Results
````
[ ]

from sklearn import datasets
from sklearn import metrics
from sklearn.svm import SVC
````
**What exactly is Support Vector Machines(SVM) ?** 
SVM is a supervised learning model. Supervised means you need a dataset which has been labeled. SVM is a linear model. What does that mean?

If your data is very simple and only has two dimensions, then the SVM will learn a line which will be able to separate the data.

**Note:** In SciKit-Learn SVC is the model used for an SVM. There's no real difference other than terminology here. Just keep in mind that in SciKit-Learn all their models are called classifiers.

Notice we are loading the iris data set with a function. Does that mean it's included in SciKit-Learn?

Exactly. There are a hand full of data sets baked into SciKit-Learn that we can use to learn about the model building process.
````
[ ]

ds = datasets.load_iris()
[ ]

model = SVC()
model.fit(ds.data, ds.target)
print(model)
[ ]

expected = ds.target
predicted = model.predict(ds.data)
# summarize the fit of the model
print(metrics.classification_report(expected, predicted))
````
# Lesson 4: Intro to MatPlotLib
Matplotlib is a tool for data visualization and this tool built upon the Numpy and Scipy framework.

It was developed by John Hunter in 2002. Matplotlib is a library for making 2D plots of arrays in Python. Matplotlib also able to create simple plots with just a few commands and along with limited 3D graphic support. It can provide quality graph/figure in interactive environment across platforms. It can also be used for animations as well.

The three basic plot types you will find are used the most often are line, scatter plots and histograms.

Some code for making these two types of plots is included in this section.

As you progress with Matplotlib, it might be useful to understand how it works fundamentally. This process is true with a lot of computer graphics processes. First, you have some data, then you "draw" that data to a canvas of some sort, but it is only in the computer's memory. Once you've drawn that data, you can then "show" that data. This is so the computer can first draw everything, and then perform the more laborious task of showing it on the screen.
````
[ ]

# Import the necessary packages and modules
import matplotlib.pyplot as plt
import numpy as np
​
# Prepare the data
x = np.linspace(0, 10, 100)
​
# Plot the data
plt.plot(x, x, label='linear')
​
# Add a legend
plt.legend()
​
# Show the plot
plt.show()
[ ]
````
````
import matplotlib.pyplot as plt
​
X = [590,540,740,130,810,300,320,230,470,620,770,250]
Y = [32,36,39,52,61,72,77,75,68,57,48,48]
​
plt.scatter(X,Y)
plt.show()
[ ]
````
````
import matplotlib.pyplot as plt
​
X = [590,540,740,130,810,300,320,230,470,620,770,250]
Y = [32,36,39,52,61,72,77,75,68,57,48,48]
​
plt.scatter(X,Y)
plt.title('Relationship Between Temperature and Mountain Dew Sales')
plt.show()
[ ]
````
````
import matplotlib.pyplot as plt
​
X = [590,540,740,130,810,300,320,230,470,620,770,250]
Y = [32,36,39,52,61,72,77,75,68,57,48,48]
​
plt.scatter(X,Y)
plt.title('Relationship Between Temperature and Mountain Dew Sales')
plt.xlabel('Cans of Mountain Dew Sold')
plt.ylabel('Temperature in Fahrenheit')
plt.scatter(X, Y, s=80, c='green', marker='X')
plt.show()
[ ]
````
````
import numpy as np
import pylab as pl
# pylab is a module in matplotlib that gets installed alongside matplotlib
# make an array of random numbers with a gaussian distribution with
# mean = 5.0
# rms = 3.0
# number of points = 1000
data = np.random.normal(5.0, 3.0, 1000)
# make a histogram of the data array
pl.hist(data)
# make plot labels
pl.xlabel('data')
pl.show()
````

# Lesson 5: Intro to NLTK
The idea of Natural Language Processing is to do some form of analysis, or processing, where the machine can understand, at least to some level, what the text means, says, or implies.
````
[ ]

from nltk.tokenize import sent_tokenize
sents = "Thanks for taking my courses. NLTK rocks!"
sent_tokenize(sents)
[ ]

# Let's tokenize some words. 
from nltk.tokenize import word_tokenize
word_tokenize("I like Mikes courses.")
[ ]

from nltk.corpus import stopwords
stopwords.words("english")
````