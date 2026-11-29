---
layout: default
title: Software Design and Engineering
---

[Back to portfolio](../)

# Software Design and Engineering

## The Original Artifact

I built Travlr Getaways in CS 465 Full Stack Development last semester so its really fresh in my mind. It is a travel website where visitors can browse trips. An Angular interface gives staff a place to manage those trips, and the Express server handles requests to MongoDB. During the code review, I found that any account with a valid login token could change trip records. A customer who had just registered had the same access to those operations as someone managing the site.

## Why I Chose Travlr and What Changed

I chose Travlr for my portfolio because I could follow a trip change from the page all the way to the database. In this version, the server assigns the customer role during registration, even if the request asks for administrator access. When a request comes in to add, edit, or delete a trip, the server checks the token first, then reads the account’s current role from MongoDB. All three routes use the same permission check. Putting that rule in one place reduces the chance of applying it differently across routes.

## Course Outcomes

Outcome 4 shows up in how the user model and express routes work together to enforce the new rule. For Outcome 5 the tests checked what happens when a request goes directly to the API. A customer could browse trips, but each attempt to change one returned a 403 and left the trip data alone. Administrators could make those changes. Missing, invalid, or expired tokens returned a 401. The code review and this explanation support Outcome 2. My Module One plan also connected Outcome 1 to  documenting instructor feedback for the portfolio.

## What I Learned

One part I had to think through was what should happen when someone’s permissions change while they are still signed in. A test account had administrator access when its token was issued. After its role was changed to customer, a request to add a trip with that same token received a 403. That helped me understand the difference between confirming who sent a request and deciding what that person can do at the time of the request.