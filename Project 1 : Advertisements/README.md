# Project 1 : Leveraged Advertisement Project Dashboard
###### Dated : 08/12/2026

### Introduction & Explanation of the Project

**The first project** implemented utilizes the Mendeley Dataset[1] which has the following rows and columns : 

* Age
* Gender
* Location
* Ad Type
* Ad Topic
* Clicks
* Click Time
* Conversion Rate
* CTR (known as Click-Through-Rate)

In Addition to these fields - i added the **AGE RANGE** field to categorically divide the data into groups as well as the **Day** field by cross referencing the day-date-month given in **Click Time** field.

For my Dashboard - I identify 3 main KPIs (Key Performance Identicators) - being **Clicks**, **CTR** and **Conversion Rate**. The reason being the following :

1. Clicks are the measure of the amount of times a particular person clicks on any unspecified ad.

2. CTR or Click Through Rate is a measure of the amount of times the clicks on the ad were meaningful.

3. The conversion rate is a measure of how the product was interacted with after click through.

The 3 inter-related KPIs are closely linked to the implementation of this project.

### Implementation

1. Preprocessing the dataset in the csv file - considering the negative values for age as well as other invalid values the dataset was cleaned

2. Defining the constraints and key values of the dataset - considering that age’s between 20 and 80 are some of the most predominant users of the internet and thus the target demographic of the internet ad space - they were considered as ideal targets for the operations

3. To consider and normalize the dataset - we defined the numerical ages into ranges of 10 (20-30, 31-40 etc) - once this was achieved - we were able to derive greater insights into the dataset

4. Other negative values such as income - for example - were not considered for a normalized condition - this is because income can be intrepreted as return on investment (ROI) on each individual advertisement - considering this - some ads can yield negative results and thus were not normalized.

-------
[1] https://data.mendeley.com/datasets/wrvjmdtjd9/1 
Tawade, Jagadish; Kulkarni, Nitiraj (2024), “Dataset: Online Advertisement Click-Through Rates”, Mendeley Data, V1, doi: 10.17632/wrvjmdtjd9.1
