# Timesheet System

## The Problem
The original timesheet for the Binghamton SA is a garbled mess. The project was initially given to two students, but they paid a contractor to build it instead, resulting in undocumented code, missing features, a clunky experience, and terrible code organization. The entire website was more or less built in a single file. Trying to navigate this code or add new features was impossible, so my team and I decided to create a new timesheet system from the ground up. This new website would have organized code, add all the missing features, and make the experience more seamless for the end user. 

## Methods
We used Ruby on Rails to build the website and followed the Agile Design Process. We had 2-week long sprints, 5 iterations, 16 user stories, and tracked everything on PivotalTracker. Every week we would meet with the story requester and the stakeholders to make sure everyone was on the same page about where the project was headed. To lead development, we used Test Driven Design and Behavior Driven Design. At the beginning of every user story, we would write RSpec unit tests Cucumber feature files to guide how we would write the corresponding feature. We incrementally increased the rigor of the tests until the feature was completed. One of the main features that I found interesting and fun to work with was the addition of Google OAuth. The original timesheet stores usernames and passwords in a SQL database, but for the new timesheet we realized it was just much faster to login with Google and we wouldn't have to worry about storing passwords securely.

## The Solution
Using Ruby on Rails we were able to locally develop the website, and eventually push it to production with Heroku. The final outcomes were:
* Google OAuth integration for more secure accounts.
* Code is well documented and features can easily be added.
* Code is stored amongst many files in an organized MVC format.
* The user experience is much faster, cleaner, and simplified.
* The entire website is tested using unit and integration tests.