# Coronavirus-COVID-19-Deaths-analysis-in-Africa
## This work will analyse COVID-19 deaths in Sudan, Egypt, Kenya, and South Africa during 2022 using Excel to explore the publishable comparisions 
### to access the  original dataset file : [here]( https://ourworldindata.org/covid-deaths)
### to access the original excel file : [here](https://github.com/fadilaalhamwi-afk/Coronavirus-COVID-19-Deaths-analysis-in-Africa/commit/2b387f1a80da017dadd912a850de08bf6a163da8) 
--- 
## Objectives
#### - Compare cumulative reported COVID-19 death rates across the four countries.
#### - Examine changes in reported COVID-19 mortality between the end of 2021 and the end of 2022.
#### - Compare available estimated excess mortality values and their uncertainty intervals.
#### - Identify differences between reported COVID-19 mortality and estimated excess mortality.
#### - Provide recommendations on how these indicators should be presented and interpreted.
  
### Overview and problem

Propose an advice to the edittor : Which comparisons should we publish, 
and what should readers know when interpreting them

### Dataset overview :
#### raw table columns: 
Entity
Code
Day
Central estimate
Lower bound, 95% uncertainty interval
Upper bound
Confirmed COVID-19 deaths (per 100,000)
Raw id
_____________________________________________________________________________________________________________
### Data organisation and preparation
#### The original dataset was first downloaded in CSV format and saved locally on the device. A project folder was then created to organise the files. Within this folder, a Raw Data folder was created to preserve the original dataset. The original CSV file was uploaded to this folder, and a separate copy was converted into Excel format and saved alongside it.

#### A separate Working Files folder was created to store the working versions of the Excel workbook and document the preparation process. The initial Excel copy was saved as version v0.1. Subsequent edits were made to working copies rather than to the original dataset, with updated versions saved sequentially as v0.2 and v0.3 - v0.8

#### _The Excel workbook was organised into several worksheets_:
##### 00 README: Documents the workbook structure and the data preparation process.
##### 01 Raw Data: Preserves the original dataset in its original structure.
##### 02 Working : Contains a working copy of the raw dataset for data preparation and analysis.
##### 03 Data 2022 
##### 04 Pivot 01
##### 05 Pivot 02 CE 
##### 06 CLeaning log 
##### 07 Comparision Summary 
##### 08 Confirmed deaths chart data 
##### 09 Excess Mortality chart data 

#### This structure was adopted to preserve the original data, maintain a clear record of changes, and keep the country-specific data organised for comparison and analysis.
___________________________________________________________________________________________________
 ### Grounding difinitions :
 #### - _Estimated excess mortality_ : the difference between the deaths that actually occured and the deaths that projected/expected to occur without covid19 pandemic
 e.g.
 
 - expected deaths: 800
 - deaths occured : 1000
 - diffrence : 200
   ##### Excess Mortality is *200* , which shows that the occured/ confirmed deaths are more than expected
   but does not nessissarily confirm that all the 200 died of corona , there could be some indiredct factors , or reasons
 
#### - _Annual increase_ : the count of deaths that increased between the first and the end of the year . 

e.g. 

- deaths on 31/12/2021 : 100
- deaths on 31/12/2022 : 150
- Annual increase : 50
  ##### So the increase is 50 per 100.000 during 2022 
 __________________________________________________________________________________________________
### Findings 
#### Average of confirmed Covid19 deaths per 100000 in 2022
|Country   |Average deaths
|---       |           ---
|Egypt     |22
|Sudan     |10
|Kenya     |10
|South Africa |120

##### the recorded confirmed deaths of covid19 was daily , but accumulative . so the best measure for comparing the values between countries is to calculate the averages 

#### the annual increase of confirmed Covid 19 deaths in 2022 in the four countries 

|Country   |Annual increase 
|---       |           ---
|Egypt     |3
|Sudan     |3
|Kenya     |0
|South Africa |18

##### interstingly Kenya showed no change in its cumulative reported COVID-19 death rate between the two year-end observations.

Reported cumulative COVID-19 deaths per 100,000 population increased between 31 December 2021 and 31 December 2022 in Sudan (+3), Egypt (+3), and South Africa (+18), while Kenya showed no change.
The central estimates of cumulative excess mortality increased between the first and last available observations in 2022 in all four countries: Kenya (+82), Sudan (+64), South Africa (+54), and Egypt (+42). These changes were calculated from observations dated 3 January and 26 December 2022, rather than from two calendar year-end values.
The two indicators show different patterns. For example, Kenya recorded no change in its reported cumulative COVID-19 death rate, while its excess mortality central estimate increased by 82 per 100,000 between the available observations.
These indicators measure different aspects of mortality. Reported COVID-19 deaths refer to officially recorded deaths attributed to COVID-19, whereas excess mortality estimates measure deaths above the expected level and may reflect direct and indirect pandemic effects, as well as other contributing factors.

Comparisons should be interpreted cautiously because the two indicators have different observation schedules, and excess mortality estimates are subject to model uncertainty.

### visualisations 
[Estimated Cumulative Excess Mortality per 100,000 Population (26 December 2022)
<img width="1028" height="63" alt="image" src="https://github.com/user-attachments/assets/3fee31e2-b514-4ba3-bea8-6d32742e93de" />
](https://github.com/fadilaalhamwi-afk/Coronavirus-COVID-19-Deaths-analysis-in-Africa/blob/main/Estimated%20Cumulative%20Excess%20Mortality%20per%20100%2C000%20Population%20(26%20December%202022).png)

[Reported COVID-19 Deaths per 100,000 Population (2021–2022)](https://github.com/fadilaalhamwi-afk/Coronavirus-COVID-19-Deaths-analysis-in-Africa/blob/main/Reported%20COVID-19%20Deaths%20per%20100%2C000%20Population%20(2021%E2%80%932022).png)
### Recommendations 
#### 1 when showing the confirmed covid19 deaths data , it should be accombined with the excess mortality to better  understand the data 
#### 2 improve the documentation/reporting  of the deaths with the deaths reasons for more reliable comparision 
#### 3 investigate the diffrences between the confirmed deaths reported and the estimated mortality .

### Data limitation

*Reported COVID-19 death rates are cumulative, so daily values should not be summed to calculate annual deaths.
Excess mortality estimates are available only on selected dates, unlike the daily reported COVID-19 death series.
No excess mortality estimate was available for 31 December 2021 in the analysed data; therefore, the excess mortality changes represent differences between the first and last available observations in 2022.
Excess mortality estimates are model-based and subject to uncertainty.
Excess mortality should not be interpreted as deaths directly caused by COVID-19 alone.*

