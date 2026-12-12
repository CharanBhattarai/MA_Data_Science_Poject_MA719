# MA_Data_Science_Poject_MA719
My Analysis of Penguines_1.CSV, Welling_city_temps.csv, & city_temps.csv datasets to answer the research questions (RQs) as listed below.
## Files
- Final_Project.ipynb - my notebook
- Penguins_1.csv - the data to answer the research questions 1-3 (as listed below)
- Welling_city_temp.csv - the data to answer the research questions 4 (as listed below)
- city_tems.csv - the data to answer the research question 5 (as listed below)
## Research Question (RQ)
I aim to answer the following research questions:

RQ1.      Do male penguins weigh more than female penguins, and by how much?

RQ2.       Which of the three species has the most variable body mass?

RQ3.       Do penguins on one island differ from those on another --- and is that really an island effect?

RQ4.       Over the past two weeks, how many days were dry where I live, and were the wet days colder?

RQ5.       Which of three cities had the widest daily temperature range last week?
## Findings
 ### RQ1: Do male penguins weigh more than female penguins, and by how much?
 #### Analysed dataset: Penguins_1.csv
 The results of the analysis confirms that male penguins weigh (Average male weight: 4513.18 grams) significantly higher than female penguins (Average male weight: 3830.93 grams). On an average, male penguins are 682.24 grams heavier than female penguins.
 ###  RQ2: Which of the three species has the most variable body mass?
  #### Analysed dataset: Penguins_1.csv
The results of the analysis confirms that  Gentoo penguins have most variable body mass as the standard deviation of their body mass distribution is highest among those three species (Chinstrap = 459.342; Adelie = 535.785; Gentoo = 594.911). Box plot and bar chart of body mass weight by species also confirmed this finding.
###   RQ3: Do penguins on one island differ from those on another --- and is that really an island effect?
 #### Analysed dataset: Penguins_1.csv
Penguin species differed across the three islands. Gentoo penguins were found exclusively on Biscoe Island, while Chinstrap penguins were found only on Dream Island. Similarly, Torgersen Island was home exclusively to Adélie penguins. Interestingly, Adélie penguins were also present on all three islands. However, the physical characteristics and measurements of Adélie penguins did not differ significantly among the islands. Based on these observations, I conclude that there is no significant effect of island location on penguin characteristics.
###  RQ4: Over the past two weeks, how many days were dry where I live, and were the wet days colder?
#### Analysed dataset: Welling_city_temp.csv
Analysing Welling_city_tems.csv dataset, I found the followings: The weather dataset for Welling contains 14 daily observations. The analysis shows that there were 9 dry days and 5 wet days during the two-week period. The average temperature on dry days was 12.44°C, whereas the average temperature on wet days was 5.66°C. This represents a temperature difference of approximately 6.84°C, indicating that wet days were considerably colder than dry days during the observation period. Overall, the findings suggest an association between rainfall and lower temperatures in Welling over the two-week period.
### RQ5: Which of three cities had the widest daily temperature range last week?
#### Analysed dataset: city_tems.csv
Analysing city_temps.csv dataset, I found that Colchester had the widest seasonal temperature range (12.5°C), followed by Manchester (12.1°C) and Cardiff (11.8°C). Plymouth had the narrowest range (10.3°C). Therefore, Colchester experienced the greatest variation in seasonal average temperatures among the six cities.
