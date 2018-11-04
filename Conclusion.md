# Deliverable 1. Preprocessing and Clustering
## Index
1. [Load Data](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#1-load-data)
2. [Correlation Analysis](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#2-correlation-analysis)
3. [Hierarchical Clustering Analysis of Features](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#3-hierarchical-clustering-analysis-of-features)
4. [Principal Component Analysis](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#4-principal-component-analysis)
5. [Normalized Data](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#5-normalized-data)
6. [Interpretation](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#6-interpretation)
   6.1. [Our real life conclusions](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Conclusion#our-real-life-conclusions)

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
After obtaining the data related to the centers of the clusters and add a new features with the number of elements per cluster we obtain the next:

![results-table](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/table_of_results.PNG?raw=true)

* First of all, let’s see the range of each variables:
   * Azimuth: [0º, 360º]
   * Pitch:   [-180º, 180º] 
   * Roll:    [-90º, 90º]
* The first thing that comes up when analysing the results is that the roll, whose values are in a range of [-90, 90] are all around 0, so this variable is not so relevant in the end.
* Then, we identify what characterize every cluster:
   * _Cluster 0_, we can appreciate a value in the Azimuth around 200º; and a very high Pitch value really close to the highest one. So we can determine that **medium Azimuth value** and a **high Pitch value** identifies this cluster.
   * _Cluster 1_, for this cluster Azimuth is almost 0 and Pitch is again close to the highest so this cluster is identified by a **very low Azimuth value** and a **very high Pitch value**.
   * _Cluster 2_, Azimuth value for this cluster is quite low and Pitch is almost -180, which is the lowest value for this variable. Then, this cluster is identified by a **low Azimuth value near to zero** and a **very low negative Pitch value**.
   * _Cluster 3_, in this cluster we can appreciate that Azimuth is around its middle value and Pitch is close to -180, its lowest value. This clusters is identified by a **medium Azimuth value** and a **very low negative Pitch value**.
   * _Cluster 4_, Azimuth value for this cluster is around its middle value (≈180), and Pitch too (≈0). Then we can determine that this cluster is identified by a **medium Azimuth value** and a **medium Pitch value**.
   * _Cluster 5_, we can appreciate an Azimuth value around three quarters of the range, so can be considered high, and Pitch is around 0, so can be considered a medium value. So, this cluster is identified by a **high Azimuth value** and a **medium Pitch value**.
   * _Cluster 6_, in this cluster Azimuth takes a value which is almost the highest one, however Pitch value is almost the lowest one. Then this cluster is identified by a **very high Azimuth value** and a  **very low Pitch value**.
   * _Cluster 7_, Azimuth value for this cluster is around 0 and Pitch is the same, almost 0. In conclusion, this cluster is identified by a **very low Azimuth value** and a **medium Pitch**.

Taking a look at the number of elements in each cluster, we can conclude that **cluster 5** is **rare** in the dataframe used as only contains 102 elements, which is only the 3.7% of the elements. On the other hand, **cluster 2** is the **most common** one as it contains 580 elements, which is the 21% of all elements. **Cluster 3** and **6** are quite common as well, but not as common as cluster 2, as they represent the 16.99% and the 16.30% respectively.

## OUR REAL-LIFE CONCLUSIONS
We download an application called Sensor Toolkit for Android Devices, in which you can see these characteristics in our device. We are going to simulate the different actions of the clusters mentioned before. For this simulation we have taken a picture physically and also in the simulator of Android Studio, where we are able to orientate the virtual device adjusting the parameters manually. Note that pictures from Android Studio Emulator are taken from a top view where Azimuth is 0 in the upper edge of the picture, and real-life pictures are oriented using real-life values, so may seem different but they represents the same orientation. 

### Cluster 2 (most common)
The most common one. This orientation is can be interpreted as leaving the device on a plane surface, faced down and oriented towards the North-East.
![cluster2](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/cluster2_interpreted.PNG)

### Cluster 3
This orientation is less common than the other but is quite common as well. It can be interpreted as leaving the device faced down on a plane surface as well but now oriented towards the South-west.
![cluster3](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/cluster3_interpreted.PNG)

### Cluster 6
This orientation is again quite common but less than the one represented by cluster 2. In this case it can be interpreted again as the device is faced down, on a plane surface but this time oriented towards the North-west.
![cluster6](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/cluster6_interpreted.PNG)


### Cluster 5 (least common)
The rare one. This is the least common orientation in this data. It can be interpreted as the device is oriented towards the South-west and a bit pitched forward. This is a weird orientation though.
![cluster5](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/cluster5_interpreted.PNG?raw=true)





