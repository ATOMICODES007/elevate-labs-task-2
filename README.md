# Exploratory data analysis

Tools used: matplotlib, seaborn, pandas and numpy. the images created can be found in the main.ipynb file

## Step 1:
 created a summary table for the dataset including numeric and non numeric data using describe

 ## Step 2:

histograms and boxplots were created for numerical columns like age and fare. 
count plots were created for categorical columns like embarked, sex,pclass etc

## step3: 

seaborn was used to create a pairplot to visualise relations between 'Age','Fare','Pclass','Embarked','Survived','SibSp','Parch'.

## step 4:

A correlation heatmap was produced for the dataset. This made visualisation of the strength of relationships between different columns more visually understandable

## step 5:

from all the visual data extraction methods inference was done and these were the results:


1. Age histogram: Most passengers were young adults, with the largest group roughly between 20 and 30 years old. The distribution tapers off at older ages. Age data is missing for some passengers, so the histogram represents only the recorded ages.
2. Fare histogram: Fares are strongly right-skewed. Most passengers paid under about 50, while a small number paid much higher fares.
3. Boxplots: The median age is about 28, and the median fare is about 14.45. Some ages above roughly 64 and many fares above roughly 65 appear as statistical outliers. These are not necessarily errors—high fares and older passengers can be valid observations. There are no negative ages.
4. Sex countplot: More women survived than died, while many more men died than survived. This suggests survival differed substantially by sex.
5. Passenger class countplot: First-class passengers had the highest survival proportion, followed by second class; third-class passengers had the lowest. The countplot shows raw counts, so the groups’ different sizes matter.
6. Embarked countplot: Passengers embarking at Cherbourg had a higher survival proportion than those embarking at Southampton or Queenstown. Southampton has the largest passenger count.
7. Pairplot and correlation heatmap: Survival is negatively correlated with passenger class (Pclass, about -0.34) and positively correlated with fare (about 0.26). These are associations, not proof of cause. The heatmap uses numeric columns only, so it does not show relationships involving categorical columns such as Sex or Embarked.
