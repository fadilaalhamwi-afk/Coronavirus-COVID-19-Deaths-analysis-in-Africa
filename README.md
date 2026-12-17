# Coronavirus-COVID-19-Deaths-analysis-in-Africa
## This work will analyse COVID-19 deaths in Sudan, Egypt, Kenya, and South Africa during 2022 using Excel to explore the publishable comparisions 
### to access the  original dataset file : [here]( https://ourworldindata.org/covid-deaths)
### to access the original excel file : [here](https://github.com/fadilaalhamwi-afk/Coronavirus-COVID-19-Deaths-analysis-in-Africa/commit/2b387f1a80da017dadd912a850de08bf6a163da8) 
--- 
## Objectives

### Overview and problem

Propose an advice to the edittor : Which comparisons should we publish, 
and what should readers know when interpreting them

### Dataset overview :
#### table columns: 
Entity
Code
Day
Central estimate
Lower bound, 95% uncertainty interval
Upper bound
Confirmed COVID-19 deaths (per 100,000)
Raw id

### Data organisation and preparation
#### The original dataset was first downloaded in CSV format and saved locally on the device. A project folder was then created to organise the files. Within this folder, a Raw Data folder was created to preserve the original dataset. The original CSV file was uploaded to this folder, and a separate copy was converted into Excel format and saved alongside it.

#### A separate Working Files folder was created to store the working versions of the Excel workbook and document the preparation process. The initial Excel copy was saved as version v0.1. Subsequent edits were made to working copies rather than to the original dataset, with updated versions saved sequentially as v0.2 and v0.3.

#### The Excel workbook was organised into several worksheets:
##### README: Documents the workbook structure and the data preparation process.
##### Raw Data: Preserves the original dataset in its original structure.
##### Working Data: Contains a working copy of the raw dataset for data preparation and analysis.
##### Country-specific worksheets: Separate worksheets were created for each of the four selected countries by extracting their records from the Working Data sheet.
#### This structure was adopted to preserve the original data, maintain a clear record of changes, and keep the country-specific data organised for comparison and analysis.

 ### Grounding difinitions :
 #### - Estimated excess mortality : the difference between the deaths that actually occured and the deaths that projected/expected to occur without covid19 pandemic
 e.g.
 
 - expected deaths: 800
 - deaths occured : 1000
 - diffrence : 200
   ##### Excess Mortality is 200 , which shows that the occured/ confirmed deaths are more than expected
   but does not nessissarily confirm that all the 200 died of corona , there could be some indiredct factors , or reasons
 
#### - Annual increase : the count of deaths that increased between the first and the end of the year . 

e.g. 

- deaths on 31/12/2021 : 100
- deaths on 31/12/2022 : 150
- Annual increase : 50
  ##### So the increase is 50 per 100.000 during 2022 
 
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

##### interstingly Kenya had no deaths in 2022 comparing to other countries 

### Recommendations 
