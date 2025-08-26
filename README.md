This project is about predicting how much can be the life of an individual based on various factors

columns of the data include 1.country 2.year 3.status 4.Life expectancy 5.Adult Mortality 6.infant deaths 7.Alcohol 8.percentage expenditure 9.Hepatitis B 10.Measles 11. BMI  12.under-five deaths 13.Polio 14.Total expenditure 15.Diphtheria 16. HIV/AIDS 17.GDP 18.Population 19. thinness  1-19 years 20. thinness 5-9 years 21.Income composition of resources 22.Schooling


I have dropped certain columns like country,year,status,total expenditure,gdp,population,Income composition of resources and schooling for better training of the model.

Based on the above data our model will predict the life expectancy of an individual.

Process of operations

1.	Loading the data into a dataFrame
2.  cleaning the data like converting datatypes, filling missing values and stripping the columns
3.	seperating target and features
4.	seperating testing and training data
5.	Training the model with training set
6.	predicting the model
7.	evaluating the model
8.	making the model predict with new set of unseen data
9.	visualisation with two parameters.


The model has been tested with new set of datas and the prediction mean squared error is 0.07 which is meagre.

