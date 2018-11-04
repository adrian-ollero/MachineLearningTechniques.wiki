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

![PCA](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/pca_clustering_plots/orientation_nd_pca_3d.png)

We can’t conclude anything from this plot, so we calculate the k-means trying to extract more information of it. 

![PCA K-Means](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/pca_clustering_plots/orientation_kmeans_pca_k8_clustered.png)

To see it in a better way we calculate the Local Outlier Factor and also plot it, we can see a bunch of outliers, that may be cause because of noise in the data, or maybe its because the k-means doesn’t give us good clusters at the end, we decided to stay with this last interpretation because k-means doesn’t use to give really good interpretable results.

![K-Means LOF](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/pca_clustering_plots/orientation_pca_outliers_LOF.png)

## 5. Normalized Data
As the dataframe in the end is composed only for three features and the PCA results are not significant so we decided to used the original data. However, even the three features represents angles, the ranges of the angles are different for each one (Azimuth: [0, 360], Pitch: [-180, 180], Roll: [-180, 180]). Then, we decided to normalize the data. 

![Normalized data](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/raw_data/orientation_normalized_data_filtered_3d.png)

Once the data is normalized we try to abstract some more information calculating k-means clustering.
In order to calculate the clusters, first we need to know which is the best value for k (number of clusters):

![Distortion and Silhouette](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/orientation_nd_distortion_and_silhouette.png)

Taking a look at the plots above we can see that best value (low distortion and high silhouette) is k=8. Now, the clustering can be performed:

![Clustering](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/orientation_kmeans_nd_k8_clustered.png)

Using LOF we can identify whether there are outliers and which are those ouliers.

![LOF](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/orientation_nd_outliers_LOF.png)

This outliers can be deleted and stored in case we need to work with them later. Now clustering must be performed again as, once outliers have been removed, the data is more accurate. Value of k is now 8 again, as we can see in the plots balow:

![Distorsion and silhouette deleted](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/orientation_nd_outliers_deleted_distortion_and_silhouette.png)

Results of clustering:

![New clustering](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/orientation_kmeans_nd_outliers_deleted_k8_clustered.png)

Then the centers are stored and can be interpreted.

## 6. Interpretation








