---
layout: default
title: Algorithms and Data Structures
---

[Back to portfolio](../)

# Algorithms and Data Structures

## The Original Artifact

I began developing Travlr in September 2026 during CS 465 Full Stack Development. It is a travel website with a public section for viewing trips and an administrative section for managing trip information that I built from scratch. The application uses MongoDB, Express, Angular, and Node.js, all tools I was instructed to use . For this CS 499 enhancement I added sorting by price and departure date so users could organize the trip list around what mattered to them.

## Why I Chose Travlr and What Changed

I selected Travlr because it was the freshest code in my mind. Having worked on it recently, I still remembered how the application was organized and where it could use improvement. It also gave me a practical way to apply algorithms and data structures to a feature someone would use. Including it in my ePortfolio shows how I can return to an existing project and build on it.

When I wrote the first trip list, it did not give users a choice of sorting order. I added a merge sort in trip-sort.ts, connected it to the component in trip-listing.ts, and added the dropdown in trip-listing.html. Users can now sort prices from low to high or high to low and departure dates from earliest to latest or the reverse. They can also return to the original order.

The code uses arrays to pair trips with comparison values and a Map to connect each dropdown option to its sorting settings. Invalid prices or dates go at the end to deal with user error while trips with equal values keep their original relative order. These decisions show how I used data structures and comparison logic to handle more than a simple list of valid, different values.

## Course Outcomes

This enhancement demonstrates progress toward Course Outcome 3 which involves designing and evaluating solutions using algorithmic principles and considering design tradeoffs. Merge sort provides O(n logn) running time and preserves the relative order of equal values in this implementation. It also requires additional memory for temporary arrays. I considered that tradeoff along with the need to keep the original trip array unchanged.

The Course Outcome 4 also applies because I used computing techniques and tools to add a useful feature to an existing application. The sorting function, Angular component, and HTML template work together to turn a users selection into an updated trip list. The completed enhancement addresses the planned sorting goal. My outcome coverage for this category remains focused on algorithm design and practical implementation, with no additional outcome needed at this stage.

## What I Learned

The biggest challenge for me was learning JavaScript from scratch while working on Travlr. I had to get used to its syntax and how data moves through the application while being on a oneweek time crunch. The Angular code also uses TypeScript, so grasping the types alongside the JavaScript behavior was part of that process. Not to mention figuring out how to use Angular and MongoDB.

Writing merge sort from scratch gave me a better understanding of how the algorithm works. I had to work through how it divides the trip list, when the recursive calls stop and how the smaller groups are combined in order. Connecting those steps in code helped me understand why the algorithm works and how to use it in the application.

Writing the algorithm also made me think about what should happen when trips have matching prices or invalid values. I wanted trips with the same price to keep their original order and invalid values to stay at the bottom even when the sorting direction changed. Working through these cases helped me understand how small decisions in the comparison logic affect the results.