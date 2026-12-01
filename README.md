# Sleep Latency

## Motivation
I became interested in tackling this data after learning how many important aspects relating our health and wellness are dependent on good sleep. Also, being a freshman in college, my sleep schedule and consistency has severely tanked so I wanted to remind myself to get better sleep and figure out the best way to do so. In my case, I have trouble falling asleep when I am already laying in bed and, on some nights, an unreasonable amount of time. Therefore, I set out to figure out what variables impact sleep latency the most. This led me to compare how screen time before bed, caffeine, and stress contribute to sleep latency. The main question I am trying to answer is which pre-bed habits and factors are most strongly associated with how long it takes people to fall asleep?

## Data Sources

For my investigation, I pulled a dataset from Kaggle titled "Sleep Health & Daily Performance Dataset". I specifically chose this dataset because it contains 100,000 individual entries that are "calibrated against peer-reviewed sources including the CDC National Health Interview Survey (2024), Sleep Foundation population studies, Frontiers in Sleep (2025), and the Framingham Heart Study." Additionally, the dataset contains 32 relevant columns sorted into 7 general groups including demographics, sleep architecture, lifestyle, psychological, health context, environmental, and targets. 

## Processing Steps

Very little processing was required for this data set as it was already very clean and organized for my project. However, for my specific goal, I wanted to filter out individuals who used sleep aid medication because I did not want this variable to affect the results of my other variables being tested. I specifically wanted to isolate the effects of the individuals pre-bed routine variables. Having a mix of individuals who took or did not take sleep medication would make the results more difficult to analyze by making it unclear whether differences in sleep latency came from someone's pre-bed habits or from the medication itself. After filtering the data, I was left with about 44,000 individual rows to work with.

## Visualization

 ![caption label](https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Latency%20Histogram.png)

I made a histogram of the sleep latency values in order to visualize the distribution and check for any odd values or skews. The histogram shows that most people fall asleep within 10-30 minutes with the peak sitting at around 19 minutes and only a very slight skew toward longer latencies.

## Analysis

<table>
  <tr><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/ScreenTime%20vs%20Latency.png"></td><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Caffeine%20vs%20Latency.png"></td><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Stress%20vs%20Latency.png"></td></tr>
   <tr><td>ScreenTime vs Latency</td><td>Caffeine vs Latency</td><td>Stress vs Latency</td></tr>
  </table>

To visualize the relationship between each pre-bed routine variable and sleep latency, I plotted each one individually. Because screen time and stress were continuous, I used hexbin plots with a simple linear regression line to check that the relationship looked roughly linear. Both show a gradual upward trend as sleep latency goes up with both more screen time and more stress. Caffeine took only a few discrete values, so I used a boxplot instead. This visualization showed that the median latency rises as caffeine increases, which also suggests a linear relationship.

One possible concern with visualizing the individual relationships this way is the potential that people have several of these habits at once. I used multiple regression, which estimates the association of each variable with sleep latency while holding the others constant. After mapping the correlation between the variables, the three predictors were nearly uncorrelated with each other all of them having a positive r values under 0.05, so there is no concern about the predictor variables affecting their individual regressions.

To measure the association of each pre-bed variable with sleep latency while holding the others constant, I fit a multiple linear regression with screen time, caffeine, and stress as predictors. Holding the other variables fixed, for each additional 30 minutes of screen time, there was about 1.5 more minutes of sleep latency, each additional 100 mg of caffeine was about 3.5 more minutes, and each additional point of stress was about 0.75 more minutes. Because these variables are measured in different units, I also fit a model with standardized variables to compare their relative strength. Caffeine had the strongest association with sleep latency (0.32 standard deviations per standard deviation increase), followed by screen time (0.29) and stress (0.16). The three predictors explain about 21% of the variation in sleep latency (R^2 = 0.213). This means that while these pre-bed habits do have an affect, most of the variation in how long it takes people to fall asleep is explained by other factors outside this model.

 ![caption label](https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Multivariate%20Regression%20Plots.png)

The diagnostic plots show no clear curvature or change in spread, and the residuals are approximately normal, so the model's assumptions appear reasonable. The banding in the plots comes from latency and caffeine being recorded in discrete values.

## Descriptions of Code and Materials
The raw data downloaded from the sources described above is contained in the sleep_health_dataset.csv file, while the code containing all the processing procedures and visualizations are contained in Sleep_Project.qmd file.

