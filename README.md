# Applied-Statistics

## by Loic Bagnoud

### Task Description 
>
The following repository is a list of 4 problems we're going to analyse the Iris Dataset, while performing statistical tests to investigate a claim
>
All analyses are contained in a Jupyter Notebook, using Python code with comments describing and explaining the methods used throughout the project. References are provided throughout the notebook, either in the relevant Markdown cells or in the code comments where appropriate. Each reference is placed close to the analysis or implementation it supports.
>
The Python interpreter is a programming language that is freely accessible and it being the most common language in Data Analysis, it makes sense that we should use it here.
>
To run the code, you will need a proper integrated development environment (IDE). It is recommended to use Visual Studio as the IDE of choice but any other IDE is capable of running this code. Visual Studio Code can be downloaded [here](https://code.visualstudio.com/)
>
### How to download this repository for access
>
    1. Please go to the following Github repository page: https://github.com/LoicBagnoud/principles_of_data_analytics
    2. Click the green Clone or download button
>
### Python and Packages used
>
To run this project, you'll need Python 3 installed on your machine. You can download the latest version from the official Python website: https://www.python.org/downloads/
>
Please make sure you follow the instructions outlined there. Additionally, this code uses several packages in order to achieve most of the tasks' objectives. It is expected that those are also properly downloaded and installed on your machine.
>
Instrutions are provided in each package below in order to install them but it is advisable to use Anaconda Distribution as it already contains these packages pre-installed. You can download Anaconda Distribution from here: https://www.anaconda.com/download/success
>
Alternatively, a requirements txt file is also provided with all of the packages that have been used, should you wish to quickly reproduce the github environment by running `pip install -r requirements.txt` to get exactly the same packages used in the project.
>
The following list outlines the packages used:

#### Numpy
>
[Numpy](https://numpy.org/) provides support for large, multi-dimensional arrays and matrices, along with a wide range of mathematical functions to perform operations on them efficiently. It's the foundation for many scientific and data libraries, including Pandas and scikit-learn. For more information on how to install Numpy, please see the following: https://numpy.org/install/
>
#### Pandas
>
[Pandas](https://pandas.pydata.org/docs/index.html) is a powerful and user-friendly Python library for working with structured data. It's especially well-suited for datasets, like the Iris dataset, where each column can hold different data types. With its efficient data structures and analysis tools, Pandas makes it easy to explore and manipulate data with both numerical and categorical values. For more information on how to install Pandas, please see the following: https://pandas.pydata.org/docs/getting_started/install.html
>
>
For more help in understanding and dealing with each package, please make sure to review and investigate the relevant documentation if anything remains unclear:
>
#### Matplotlib

[Matplotlib](https://matplotlib.org/) is a Python library used to create visualisations of data. It provides a wide range of tools for producing graphs and charts, making it easier to identify patterns, trends and relationships within datasets. In this project, Matplotlib is used to create histograms, scatter plots and regression lines to help illustrate the results of the statistical analyses. For more information on how to install Matplotlib, please see the following: https://matplotlib.org/stable/install/index.html

#### SciPy

[SciPy](https://scipy.org/) is a Python library designed for scientific and technical computing. It provides a wide range of mathematical and statistical functions that build upon NumPy. In this project, the `scipy.stats` module is used to work with normal distributions, perform Welch's t-tests and conduct one-way ANOVA. For more information on how to install SciPy, please see the following: https://scipy.org/install/

#### scikit-learn

[scikit-learn](https://scikit-learn.org/) is a Python library designed for machine learning and data analysis. Alongside its machine learning algorithms, it provides access to several built-in datasets commonly used for educational and analytical purposes. In this project, scikit-learn is used to load the Iris dataset, which serves as the basis for all four statistical analyses. For more information on how to install scikit-learn, please see the following: https://scikit-learn.org/stable/install.html


- [Numpy Documentation](https://numpy.org/doc/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/index.html)
- [Matplotlib Documentation](https://matplotlib.org/stable/index.html)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
- [scikit-learn Documentation](https://scikit-learn.org/stable/user_guide.html)