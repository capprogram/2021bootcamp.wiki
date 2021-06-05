# Welcome to the 2021bootcamp wiki!

## _Information and materials will be organized here._

## Basics:
[Install nano](https://github.com/capprogram/2021bootcamp/blob/master/install-nano.md)     
[Git prep](https://github.com/capprogram/2021bootcamp/blob/master/git-prep.md)

## Plain-Text Editing: 
[vi tutorial](https://github.com/capprogram/2021bootcamp/blob/master/vi.md)     
Even if you prefer nano or emacs or another programming editor, you should learn the basics of vi, because you may sometimes find yourself inadvertently dumped into vi when using git or linux. Note that vi is installed by default for Linux/Mac and comes with Git Bash for Windows (see "Git prep" above under Basics).   
[optional: emacs installation](https://www.gnu.org/software/emacs/download.html)     
Emacs is comparable to nano as just a code editor, but it may be more useful to you down the line -- it has many powerful features after decades of development from the Gnu community. Optionally install emacs for Windows (go into the directory with the latest version and download the appropriate installer) or Mac and run the built-in tutorial in the emacs help menu. (FWIW, your instructor uses emacs.)

## Version Control:
[Git and GitHub tutorial](https://github.com/capprogram/2021bootcamp/blob/master/git-tutorial/00-contents.md) -- NOTE: this tutorial is best done with a partner.

## Python:
* Visit this [Python Basic Data Analysis Tutorial](https://github.com/capprogram/2021bootcamp/blob/master/basic_data_analysis_tutorial/python-data-analysis.md) for instructions on installing Anaconda Python 3 [REQUIRED] and getting started on Python data analysis [as appropriate to your level]
* As appropriate to your level, complete the [Python programming tutorial at learnpython.org](http://www.learnpython.org) using these [companion notes](https://github.com/capprogram/2021bootcamp/blob/master/programmingtutorial/CompanionDocLearnPython.pdf). Only do the tutorial sections indicated in the notes.
* As appropriate to your level, complete this [Jupyter Notebook Tutorial](https://github.com/capprogram/2021bootcamp/tree/master/explorejupyternotebooks/README.md) to get a simple introduction to Jupyter notebooks, which we will be using in several Boot Camp tutorials
* Follow along with [these notes on vector math, broadcasting, and vectorizing your code](https://github.com/capprogram/2021bootcamp/tree/master/vectormath/README.md)
* Complete this [Best Practices Tutorial](https://github.com/capprogram/2021bootcamp/tree/master/bestpractices/README.md) to learn how to debug, speed up, and otherwise optimize code -- NOTE: this tutorial is best done in consultation with other Boot Campers and Boot Camp instructors.
* Optionally complete this [Tutorial on Pandas](https://github.com/capprogram/2021bootcamp/tree/master/pandastutorial/README.md), a powerful data analysis and manipulation package

## Basic Statistics:
### Laws of Probability, Probability Distributions, Random Sampling, Uncertainties, and Confidence Intervals
* For background, look at these [slides on basic statistics](https://github.com/capprogram/2021bootcamp/blob/master/BasicStatsI.pdf)     
* Complete this [Monte Carlo Methods tutorial](https://github.com/capprogram/2021bootcamp/blob/master/montecarlomethods/README.md), including examples involving confidence intervals, determining areas, and inverse transform sampling   
### Hypothesis Tests
* Complete this [Tutorial on Hypothesis Tests for Correlations and Distributions](https://github.com/capprogram/2021bootcamp/blob/master/hypothesistests/README.md) including an introduction to Kernel Density Estimation (KDE) as an alternative to histograms
### Fitting Models    
This is a complicated topic (!) and we'll take it one step at a time. Most people are vaguely familiar with frequentist methods for fitting functions to data, but haven't really thought deeply about them. We'll dig into frequentist methods first and come back to Bayesian methods later.    
* Review these [slides on chi-squared values and maximum likelihood fitting](https://github.com/capprogram/2021bootcamp/blob/master/MaximumLikelihoodBasics.pdf)
* Complete this [Tutorial on Interpreting Chi-Squared](https://github.com/capprogram/2021bootcamp/blob/master/interpchi2/README.md), in which you will generate and fit fake data using the parameter-free function y=1/x
* Complete this [Tutorial on Parameter Estimation by Maximum Likelihood Model Fitting](https://github.com/capprogram/2021bootcamp/blob/master/fitting-basic/README.md), in which you will generate and fit fake data using the function y = slope*x + intercept.
* This [Tutorial on Bayesian Parameter Estimation](https://github.com/capprogram/2017bootcamp-general/blob/master/bayesian_paramfitting_tutorial.md) is a sequel to the frequentist tutorial above.
### Bootstrapping    
* Complete this [Tutorial on Bootstrapping](https://github.com/capprogram/2021bootcamp/blob/master/bootstrapping/README.md)
* Repeated bootstrapping can get computationally demanding -- optionally take a look at this [Un-Tutorial on Multiprocessing](https://github.com/capprogram/2017bootcamp-general/blob/master/multiprocessing.md) explores how to speed up such an embarrassingly parallel computing task [Warning: not updated from 2017, may contain Python 2.7 code.]  
### Model Selection
* Complete this [Frequentist & Bayesian Model Selection Tutorial](https://github.com/capprogram/2017bootcamp-general/blob/master/modelselection/README.md) to learn how to decide between a first-order or second-order polynomial fit in a dicey case


## Advanced Topics:
###Machine Learning
[A tutorial on Convolutional Neural Networks (CNNs)](https://github.com/capprogram/2021bootcamp/tree/master/CNN)