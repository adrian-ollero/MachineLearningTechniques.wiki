In this wiki page we will take a look to the results obtained as final delivery of this subject.

# DATA USED
The dataframe used in this delivery is T2, from where we select only three features of the Orientation. This features are **pitch**, **roll** and **azimuth**, which are the ones we knew the most as we used them in the first delivery. In fact, now we just used the raw data, not clusted or treated.

Then, the dataframe is merged with Moriarty dataframe and for each record, a 0 is assigned if there is no attack and a 1 is assinged if there is an attack.

# MODELING
## First Approach
Firstly we used Gaussian Naive-Bayes model and it is applied to the whole dataframe:

![Gaussian FA](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/Wiki/NB_G_1.png)

The result is bad, as there is no attacks predicted. Then, we decided to try with Complement Naive-Bayes which result is quite better:

![Complement FA](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/Wiki/NB_C_1.png)

## Second Approach
For this second approach we first balance the data using K-means clustering with k=6, which result is shown in the plot below, but only for the last 20000 records, where the most 1 can be found, and also we discarded the Azimuth feature as is not relevant for the results.

![Kmeans clusteirng](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/Clustering.png)

Then we tried Complement Naive-Bayes, which results are the best:

![Complement SA](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/Wiki/NB_C_2_a.png)

![Complement SA b](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/Wiki/NB_C_2_b.png)

Finally we applied KNN, but did not work for our data.

![parametrization ](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/KNN_Parametrization.png)

![KNN ](https://github.com/adrian-ollero/MachineLearningTechniques/blob/Entregable2/img/KNN_ConfussionMatrix.png)

# Improvement Proposal
In order to improve the quality of the results we should apply the following:
* Repeat this second approach but, intead of using just the last 20000 records, use the whole dataframe. We would need more computational resources.
* Chooose other features for the analisys and repeat all the process.

