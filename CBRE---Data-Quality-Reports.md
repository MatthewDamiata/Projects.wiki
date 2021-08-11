# Data Quality Reports

## The Problem
There exist three Excel reports (Data Quality Stats Report, Weekly Testing Issues Report, Weekly Onboarding Report) that people from multiple teams use. These reports are critical for some employees to complete their work, as they provide a place to validate certain data and see trends within it. While the Excel reports are good at aggregating data, they have many setbacks:
* Every week, someone must download the files, query the database 10+ times to get the aggregated stats, create new rows in all 3 excel spreadsheets, copy over all the data, and email it to a distribution list.
* Only aggregate data is shown, you cannot see any of the raw data behind the stats.
* There are no visualizations, making trends difficult to see.
* Pivots are limited to what Excel can do.
* People waiting for the new, updated forms can't do their job until it is sent out.

## The Solution
Converting these Excel files to dynamic and interactable PowerBI files was my project over my 3 months at CBRE. The final outcome yielded the following results:
* There is a dedicated SharePoint link for each form, that is refreshed weekly at a specified time automatically.
* The reports have drill-through functionality so that you can click on a cell that may say "15 New Issues" and see the 15 raw data rows that correspond to that aggregation.
* Customized visualizations as per the stakeholders request that are dynamic in that you can change the timeline to be daily, weekly, monthly, quarterly, or yearly.
* Extensive pivots for every column in every table, with filters that can handle every operation (is, is not, contains, does not contain, etc.)

## Methods
The main tools I used to accomplish this were PowerBI, DAX, PowerQuery, and SharePoint. First, I recreated the reports with only the aggregated stats by querying the database that the people who manually update it also use. Once this was done, I had a meeting with stakeholders and I took their feedback and added visualizations to get a better look at the data. Next, I drafted unique queries to fetch the data behind the aggregation. This allowed me to create drill-through tables. This is where DAX and PowerQuery came in handy, they allowed me to manipulate the data such that I could have multiple relationships between queries and create the linked tables. Last was the automation part of the reports. Instead of directly querying the database, a co-worker created a workflow on Ataccama that produced a flat file with all of the queries I run. Then, my report picks up that file and uses the data there to refresh itself every week in SharePoint.