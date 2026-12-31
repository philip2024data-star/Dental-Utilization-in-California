# Dental-Utilization-in-California
This data exploration project dives deeper into analyzing specific trends within California’s Medicaid network of providers. These providers and services categorized into type of coverage delivery systems, services, and age groups. Stakeholder's want to know how can we improve increased dental utilizations amongst population based on previous years. This includes reducing costs on treatment services, understanding which delivery system has the most impact, and gathering real testimonies on strategies from providers in how they managed high patient populations. 

## 🗝️ Key Questions
- Who are the most utilized providers and how are their patient flow?
- What is the most prominent delivery system amongst medicaid.
- How do we decrease treatment costs overall?

## 🎯 Objectives
- Assess provider network performance by identifying high-volume providers and examining differences in patient reach and service volume.
- Monitor program trends over time to evaluate changes in dental utilization in different age groups and also comparing types of amongst them. 
- Evaluate delivery system performance by comparing dental service utilization across Medi-Cal delivery systems.

## 🛠️ Tools Used
- Tableau
- Google Sheets
- Google Big Query

## 📊 Data Gathering
- Data regarding "Dental Utilization By Provider" was provided through the Official Government Data Source using the three previous years files -> https://catalog.data.gov/dataset/dental-utilization-by-provider?from_hint=eyJxIjoiZGVudGFsIn0=&utm_source=chatgpt.com

## 🤖 Data Transformation and Cleaning
- Three separate datasets 2022, 2023, and 2024 was cleaned utilizing Google Big Query SQL function with the following code to eliminate any insignificant values. Files were stored as .csv files and imported into google sheets for further transformation.
```sql
SELECT
`RENDERING NPI`,
`PROVIDER LEGAL NAME`,
`CALENDAR YEAR`,
`DELIVERY SYSTEM`,
`PROVIDER TYPE`,
`AGE GROUP`,
`ADV USER CNT`,
`ADV SVC CNT`,
`PREV USER CNT`,
`PREV SVC CNT`,
`TXMT USER CNT`,
`TXMT SVC CNT`,
`EXAM USER CNT`,
`EXAM SVC CNT`


-- ONLY SELECTING COLUMNS RELEVANT TO DATA, REMOVING ANNOTATIONS SIGNIFYING LITTLE OR NEGLIGIBLE DATA POINTS


FROM `lofty-seer-518115-c5.Dental_Utilization_By_Provider.2024`
WHERE
 `ADV USER CNT` IS NOT NULL
    AND `ADV SVC CNT` IS NOT NULL
    AND `PREV USER CNT` IS NOT NULL
    AND `PREV SVC CNT` IS NOT NULL
    AND `TXMT USER CNT` IS NOT NULL
    AND `TXMT SVC CNT` IS NOT NULL
    AND `EXAM USER CNT` IS NOT NULL
    AND `EXAM SVC CNT` IS NOT NULL


-- REMOVING POINTS THAT ARE EMPTY FILTERING WITH NULL WHICH ARE ALSO ASSOCIATED WITH ANNOTATION VALUES '1' OR '2'


ORDER BY `RENDERING NPI`;
```
- With Google Sheets, basic filtering was done to ensure data consistency. New tables created based on total sum of services/users/treatments based on year and delivery systems.
- ![Preview Google Sheets Screenshot](https://github.com/philip2024data-star/Dental-Utilization-in-California/blob/main/2022-2024dentalpreview%20google%20sheets.png)
- Link to tables -> https://docs.google.com/spreadsheets/d/1jaSlDEg20uTkguQOB4512MtM5d-8fbn3DnGr9NJRQWg/edit?usp=sharing 


## 📈 Dashboard Preview
![Dental Utilization Dashboard Preview](https://github.com/philip2024data-star/Dental-Utilization-in-California/blob/main/Dashboard-previewcalifornia.png) 
Interactive Dashboard link -> (https://public.tableau.com/app/profile/philip.nguyen5811/viz/CompleteDentalutilization/Dashboard13)

## 🔎 Findings
- Data Dashboard was fabricated using Tableau incorporating an interactive feature in dynamic year and type of service changes. Based on the chart "Provider Total User and Service Counts" we are able to identify top providers regarding different services each year. Based on year 2024, provider "Shetty Kishore V" was identified as the top provider in majority of categories.
- From the table "Comparing Delivery Systems FFS, GMC, HPSM, PHP in Years 2022-2024" we find the most impactful Medicaid delivery system was FFS.
- Lastly from the graph "Preventative vs. Treatment Services Counts Ages 0-20 years old" and "Preventative vs. Treatment Services Counts in Ages 21+ Years Old", we found that younger patients between ages 0-20 are receiving more preventative services compared to adults over the age of 20 ratio wise.

## 🧐 Analyst and Reccomendations
- Initiatives stakeholders should take before finalizing decisive decisions: contacting high patient based providers will allow for proper testimonies in their strategies on managing patient bases. 
- Focusing on FFS, we may allocate most of our resources into FFS as it has the most impact or see why patient bases are gravitating towards FFS then other delivery systems. This may be done through surveys taken before dental appointments when gathering insurance information.
- Because younger age groups tend to have more preventative care, we may find certain application that can be related to adult care to lower treatment service numbers. Start by initializing preventative recommendations to parents of children, stressing the importance of preventative care through brochures, dual conversation in child and parent dental care, or easier appointment set up to persuade exam visits. 

## 👤 Author
Philip Nguyen

[GitHub Profile](https://github.com/philip2024data-star)
