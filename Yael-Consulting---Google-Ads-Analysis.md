# Google Ads Analysis

## The Problem
Google Ads is the largest ads platform in the world, but it can be hard to aggregate data across multiple accounts with very specific settings. My time at Yael Consulting was spent creating Google Ads Scripts to generate 23 reports using the Google Ads/AdWords APIs so that the marketing managers could more easily check accounts for errors or spot trends in data. The Google Ads UI does allow for this, but it requires many clicks and if you ever close the tab or lose your spot it can take upwards of 3 minutes to get back to where you were with all the settings correct. 

## Methods
To create these reports, I used Google Ads Scripts which has a base of JavaScript, but allows for seamless API integration to Google Ads and other Google services. Many of the reports I created were not natively supported by Google Ads Scripts, so I had to resort to using GAQL (Google Ads Query Language) so I could get the exact data I needed. Once I got the data, I sent it all to a Google Sheets file and shared it with the appropriate people. Lastly, I scheduled the scripts to run every day, very early in the morning such that there would be fresh reports waiting in Google Drive for the marketing managers. One of the problems I faced was the issue of the scripts only being allowed to run for 30 minutes before Google stopped execution. The way I got around this was by using the executeInParallel() method which allows the same operation to be run across a maximum of 50 Google Ads accounts at once.

## The Solution
After the reports were created, I saw the following outcomes:
* 23 self service reports that refresh every morning before the marketing managers get to work.
* Unique, customized reports that went through multiple rounds of scrutiny by the whole team.
* Google Sheets integration such that anyone who had permission could continually access the reports every day.
* Data aggregation at a greater scale such that trends and outliers are easily identifiable.
