## Date: 04-11-2018
## Topic: Final steps to complete this task
## Description:
* First of all we create a new column in the dataframe of the centers, in which, this column is the sum of each element.
* After that we start with the interpretation. Details in the following part:

## RESULTS INTERPRETATION 
*Note: for simplicity we will refer the different characteristics by its name without the ‘mean’ word in all descriptions below.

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