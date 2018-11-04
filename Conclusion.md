# Deliverable 1. Preprocessing and Clustering
## 1. Load data
After observing the dataset, we have decided to obtain only the necessary features. In this case we filter by the Gyroscope and Orientation. Also, to reduce the number of elements, we filtered by two days (the 3rd and 4th), and in addition we reduce the elements merging every 3 of them into one calculating its mean.

As we have two different features (Gyroscope and Orientation) we split them into two different problems, in order to analyze each of them in different ways and scripts.

## 2. Correlation Analysis
Once data was filtered we realised that, after computing the correlation between all features, some of them had a correlation of almost 1, so we got rid of those which did not fit our needs. 
![Correlation of all variables](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/correlation/orientation_correlation_all.png)

 After taking a look at this plot we realised that those variables that were so correlated were called *_MEAN, *_MEDIAN and *_MIDDLE_SAMPLE (where * means the name of a feature). Then we decided to keep just those called *_MEAN. Now there are only three features to work with.

This is the correlation plot of the three features selected:
![Correlation of features selected](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/correlation/orientation_correlation_filtered.png)
Heatmap:
![Heatmap](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/correlation/orientation_correlation_filtered_heatmap.png)

## 3. Hierarchical Clustering Analysis of Features
We build the hierarchical clustering for the 3 features left for the Orientation, to do it we normalize the data because the 3 features were in a different range. But we really can’t extract any useful information about it, as there are only a few of them and the plot isn’t significative.
![HCA diagram](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/orientation_hcaf_dendogram.png)

## 4. Principal Component Analysis

Principal component analysis (PCA) is a popular technique for dimensionality reduction. PCA is an orthogonal linear transformation that turns a set of possibly correlated variables into a new set of variables that are as uncorrelated as possible.


