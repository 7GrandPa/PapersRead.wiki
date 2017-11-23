> Opprentice is abbreviation of Operators apprentice.

There are many detectors have been proposed many years ago to detect the anomaly of service performance. However, those detectors require manually and iteratively tuning parameters and thresholds, that make those detectors hard to deploy and time consuming.

The paper proposed a novel approach to tackle this challenge by using supervised machine learning. The core idea of this paper is:
1. generate training set from historical data
2. use tens of traditional detectors with different parameters to extract features, which means one traditional detectors may extract N features.
3. at the same time, operators label data by using a labeling tool, which is convenient to do so.
4. build a machine learning model using random forest, suppose the data are in Gaussian distribution.
5. train the model and validate the model.
6. predict the anomaly of recent data.


***
the anomaly data is rare, and it's better to use recall and precision to evaluate the performance of the model.

***
it's cool to use traditional detectors to extract features with different combination of parameters.

***
the model are sensitive to parameters and there could be a lot of redundant data, so it's a wise choice to use random forest which has a highly robust properties.

***
Besides, in the decision tree, a feature is more important for classification if it is closer to the root. A fully developed tree is very sensitive to noisy data and features. which is called overfitting.

**Finally, the paper is all about how to use Machine Learning model to automatically combine numerous traditional detectors to detect the anomaly without parameters and thresholds tuning which is time consuming.**




