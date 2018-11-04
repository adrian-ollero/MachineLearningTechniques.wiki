## Date: 04-11-2018
## Topic: Final steps to complete this task
## Description:
* First of all we create a new column in the dataframe of the centers, in which, this column is the sum of each element.
* After that we start with the interpretation. Details in the following part:

## RESULTS INTERPRETATION 
*Note: for simplicity we will refer the different characteristics by its name without the ‘mean’ word in all descriptions below.

/////////// FOTO TABLA RESULTADOS

* First of all, let’s see the range of each variables:
   * Azimuth: [0º, 360º]
   * Pitch:   [-180º, 180º] 
   * Roll:    [-90º, 90º]
* The first thing that comes up when analysing the results is that the roll, whose values are in a range of [-90, 90] are all around 0, so this variable is not so relevant in the end.
* Then, we identify what characterize every cluster:
   * _Cluster 0_, we can appreciate a value in the Azimuth around 200º; and a very high Pitch value really close to the highest one. So we can determine that **medium Azimuth value** and a **high Pitch value** identifies this cluster.
   * _Cluster 1_, for this cluster Azimuth is almost 0 and Pitch is again close to the highest so this cluster is identified by a very low Azimuth value and a very high Pitch value.