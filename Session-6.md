# Session 6
## Date: 28-10-2018
## Topic: Do all the tasks now using the Gyroscope
## Description:
* Basing our script in the tasks performed for the Orientation we have now done the same on the Gyroscope data but we found some issues related with the higher number of features.
* One of those problems is that HCA gave us some groups, but we don’t really know how to use them in order to reduce the features of the data
* Other problem is the calculation of k value, where the silhouette is almost horizontal.

## Issues to be asked:
* Correlation of the Gyroscope features (columns 8 and 11)
* How can we reduce the columns using the hierarchical clustering?
* We didn’t reduce the columns, and when drawing the silhouette and distortion, the silhouette was an almost horizontal line. We decided to use k = 5, was that ok?
