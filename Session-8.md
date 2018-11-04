## Date: 01-11-2018
## Topic: Proceed to the Interpretation of the clusters
## Description:
* First of all we store each cluster in a csv file and the outliers to another one.
* Then we search information about what is the Azimuth, Pitch and Roll orientation values:

![oreintation-parameter-description](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/doc_img/azimuth_pitch_roll_description.PNG?raw=true)
* So we find that Azimuth values goes from -180 to 180, Pitch from -180 to 180 and Roll from -90 to 90. We also download an application in order to reproduce the values in our mobile phones.

## Some theories
* We think that azimuth is not so relevant because it represents the orientation respect to north and clusters seemed to be more differentiated. However, we tried to cluster data only with roll and pitch information, where we got only 5 clusters, the clusters centers are all around value 0 in the roll feature.
![theory1 - plot pitch and roll](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/pitch_roll_2d_clustering_k5.png?raw=true)
* Then we tried to combine these three values, looking for some other information. For example, we have combined azimuth information and roll, and this is the result (clustering already done with k=8):
![theory2 - plot azimuth and roll](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable1/img/n_data_clustering_plots/azimuth_roll_k8.png?raw=true)

All these theoreis where discarded after a meeting with Francisco, where we realised this were not the task asked and we started a new way of interpreting the results. All details about this new way of interpret in [Session 9 page](https://github.com/adrian-ollero/MachineLearningTechniques/wiki/Session-9).
