# Sleep Latency

## Motivation
I became interested in tackling this data after learning how many important aspects relating our health and wellness are dependent on good sleep. Also, being a freshman in college, my sleep schedule and consistency has severely tanked so I wanted to remind myself to get better sleep and figure out the best way to do so. In my case, I have trouble falling asleep when I am already laying in bed and, on some nights, an unreasonable amount of time. Therefore, I set out to figure out what variables impact sleep latency the most. This led me to compare how screen time before bed, caffeine, and stress contribute to sleep latency. The main question I am trying to answer is which pre-bed habits and factors are most strongly associated with how long it takes people to fall asleep?

## Data Sources

For my investigation, I pulled a dataset from Kaggle titled "Sleep Health & Daily Performance Dataset". I specifically chose this dataset because it contains 100,000 individual entries that are "calibrated against peer-reviewed sources including the CDC National Health Interview Survey (2024), Sleep Foundation population studies, Frontiers in Sleep (2025), and the Framingham Heart Study." Additionally, the dataset contains 32 relevant columns sorted into 7 general groups including demographics, sleep architecture, lifestyle, psychological, health context, environmental, and targets. 

## Processing Steps

Very little processing was required for this data set as it was already very clean and organized for my project. However, for my specific goal, I wanted to filter out individuals who used sleep aid medication because I did not want this variable to affect the results of my other variables being tested. I specifically wanted to isolate the effects of the individuals pre-bed routine variables. Having a mix of individuals who took or did not take sleep medication would make the results more difficult to analyze by making it unclear whether differences in sleep latency came from someone's pre-bed habits or from the medication itself. After filtering the data, I was left with about 44,000 individual rows to work with.

## Visualization

 ![caption label](https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Latency%20Histogram.png)

I made a histogram of the sleep latency values in order to visualize the distribution and check for any odd values or skews. The histogram shows that most people fall asleep within 10-30 minutes with the most values sitting at around 19 minutes and no strong skew to either side. 

## Analysis

<table>
  <tr><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/ScreenTime%20vs%20Latency.png"></td><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Caffeine%20vs%20Latency.png"></td><td><img src="https://github.com/omorris-source/Personal-Data-Set-Project---Omorris/blob/main/Stress%20vs%20Latency.png"></td></tr>
   <tr><td>ScreenTime</td><td>Caffeine</td><td>Stress</td></tr>
  </table>
