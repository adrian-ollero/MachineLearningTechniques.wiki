# Deliverable 1. Preprocessing and Clustering
## 1. Load data
After observing the dataset, we have decided to obtain only the necessary features. In this case we filter by the Gyroscope and Orientation. Also, to reduce the number of elements, we filtered by two days (the 3rd and 4th), and in addition we reduce the elements merging every 3 of them into one calculating its mean.

As we have two different features (Gyroscope and Orientation) we split them into two different problems, in order to analyze each of them in different ways and scripts.

## 2. Correlation Analysis
Once data was filtered we realised that, after computing the correlation between all features, some of them had a correlation of almost 1, so we got rid of those which did not fit our needs. 
![Correlation of all variables](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/correlation/orientation_correlation_all.png)
 