---
layout: default
title: Databases
---

[Back to portfolio](../)

# Databases

## Artifact Description

My artifact is Travlr, a travel website I built in CS 465 Full Stack Development last semester. It effectively stores trip information in MongoDB that then handles requests through Express, and has an Angular administration interface. For the database enhancement, I worked on price storage and added a way to find trips by resort and departure dates.

## Artifact Selection and Improvements

Travlr made sense for my portfolio because I could follow a database change all the way to the screen. A stored price has to work with the forms, the API and the trip listing. That connection gave me room to show how I handle data across an application. It also fits the kind of backend work I want to do as I work toward system architecture.

Prices were originally stored as text in a field called perPerson. I changed that to priceCents where $125.50 becomes 12550. The model now requires a nonnegative whole number of cents within JavaScripts safe integer range. I updated the API, seed data, and Angular forms to match while keeping dollar amounts on the screen. Existing records needed attention too. The migration script previews the changes and saves a backup before applying them. It checks the converted prices before removing the old field. All five trips in  my database were converted when I ran it.

The search lets users choose a resort and a range of departure dates. To support that query I added a compound index on resort and start. In the recorded test with 50,000 generated trips, the query without the index examined every document. With the index, it examined 42. Both returned the same 42 trips, so the reduction did not come from leaving out results. These numbers apply to the test data and query used.

## Course Outcomes with Plan Updates

I made progress toward the outcomes in my plan, although one planned feature is still unfinished. Comparing the query with and without the index addresses Outcome 3 which involves evaluating computing solutions and their tradeoffs. The index  reduced document scanning, but it also needs storage and maintenance when records change. Connecting the revised database to the API and forms addresses Outcome 4. For Outcome 5 I added price and search validation to help prevent invalid data from reaching database operations. The administrator checks from my software design enhancement also restrict trip changes. Explaining these decisions and results in writing supports Outcome 2.

One difference from my Module One plan is the reporting feature. I had planned an administrator report showing trip counts and minimum, maximum and average prices. The completed search returns matching trips without calculating those summaries. My outcome claims therefore focus on the migration, validation, search and index testing that I completed. The summary report and its restrictd access are still unfinished.

## Reflection regarding Enhancement

One challenge was keeping the price consistent as it moved through the application. The database stores cents, but someone filling out a form expects dollars. Changing only the database field would leave the rest of the application working with the old format. Following a price from the form to storage and back helped me understand why a small schema change can require changes in several files.

Existing records made this different from simply updating the seed file. I needed to check the old prices before changing them and keep a backup in case something went wrong. Running the migration again also had to leave converted prices alone. Working through those cases gave me a better idea of what it takes to change a database that already contains useful information.

Dates required some care as well. If someone selects an ending date, a trip departing later that day should still appear. The query includes the whole final day in UTC by stopping just before the following day begins. The index test taught me a separate lesson. Seeing the right trips on the page does not tell me how many records the database examined to find them. Checking the execution statistics gave me evidence that the index helped this particular search.