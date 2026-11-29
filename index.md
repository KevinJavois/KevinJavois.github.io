---
layout: default
title: Kevin Javois | Computer Science ePortfolio
---

# Kevin Javois
## Computer Science ePortfolio

## Professional Self-Assessment

Working through the Computer Science program at Southern New Hampshire University gave me more to think about than whether my code runs. I started paying closer attention to how information moves through a program and how one decision can affect several other parts. System architecture was already the direction I wanted to pursue. Through my coursework, I have gained a clearer understanding of what that work involves and how much I still have to learn. This portfolio gives me a way to show that progress through the changes I made and the reasoning behind them.

Some of that progress came before I worked on Travlr. For the DriverPass project in CS 255, I used a client's requests to develop requirements and system diagrams. A request could sound straightforward until I had to work out how it would function within the system. Putting those details into diagrams helped me recognize questions that needed answers before development could begin. The Gaming Room project in CS 230 required a different kind of thinking. I considered operating platforms, storage, and security when recommending a design. Both projects gave me practice making decisions based on what a system needed and explaining those choices to someone else.

Working in healthcare has influenced how I approach communication. People may come into a conversation with different concerns or different levels of understanding, so I try to clarify what is needed before making assumptions. That habit carries over to software development. Another person should be able to follow the reasoning behind my work without having to guess what I intended. Although I completed my capstone enhancements individually, I used comments, documentation, and a code review to make the changes easier to understand. These practices give me a foundation for contributing to a development team.

Explaining technical work took practice throughout the program. With DriverPass, I needed to present a system in terms a client could follow. My capstone code review called for more detail because the audience needed to understand the existing code and the changes I planned. Preparing both types of material helped me become more aware of what the audience needs from an explanation. I still want to improve in this area, especially when discussing a complicated design without making the explanation harder than it needs to be.

Algorithms became more meaningful to me when I could connect their behavior to something visible in an application. In Travlr, sorting trips involved decisions about equal prices, invalid values, and the original order of the list. A result could appear sorted and still behave poorly in those situations. Working through them helped me look beyond the usual inputs and consider the tradeoff between sorting efficiency and additional memory. My database coursework brought attention to a related issue. The way information is stored affects what the application can reliably do with it. Earlier SQL work gave me experience organizing records and writing queries, while Travlr gave me an opportunity to apply those ideas in MongoDB.

Security is another area where my thinking has developed. In CS 305, the Artemis Financial project introduced practical work with HTTPS, checksums, and dependency analysis. Each addressed a different concern, which helped me see why one security measure cannot cover an entire application. That lesson carried into my review of Travlr. The application checked whether someone was logged in, but that did not establish whether the person should be allowed to change trip information. Adding administrator restrictions gave me experience enforcing permissions on the server. It also encouraged me to ask what a user could do beyond the actions shown on the page.

Travlr is the main artifact in this portfolio because it allowed me to work across several connected parts of an application. The original code shows where I began. The enhanced version includes administrator restrictions, trip sorting, and database changes involving price storage and trip queries. Each enhancement addresses a different category, but the changes belong to the same application and need to work together. The code review and narratives explain the problems I identified, the choices I made, and what I learned while making those changes.

As I finish the program, I have a better foundation for pursuing backend development and eventually system architecture. I value being able to explain a decision, check whether it works, and recognize its limitations. Preparing this portfolio pushed me to support my descriptions of my skills with actual work. I still need experience with larger systems and development teams, but I can build on what I have learned about requirements, communication, algorithms, databases, and security. Those are the areas I intend to keep developing as I move into the field.

## Portfolio Contents

- [Code Review](#code-review)
- [Travlr Getaways](#travlr-getaways)
- [Software Design and Engineering](#software-design-and-engineering)
- [Algorithms and Data Structures](#algorithms-and-data-structures)
- [Databases](#databases)
- [Enhancement Walkthrough](#enhancement-walkthrough)

## Code Review

Before making the capstone enhancements, I reviewed the existing Travlr application and identified areas to improve. The video walks through the original code and my plans for software design and engineering, algorithms and data structures, and databases.

<video controls preload="metadata" style="width: 100%; max-width: 960px;" aria-label="Travlr original code review">
  <source src="videos/Travlr%20Review.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>

[Open or download the original code review video](videos/Travlr%20Review.mp4)

## Travlr Getaways

I developed Travlr Getaways in CS 465 and returned to it for my capstone. The application includes a customer travel website and an administrative interface for managing trips. Using the same project across three enhancement categories allowed me to work on connected parts of the application.

The original version shows the application before my capstone changes. The enhanced version includes the improvements described below.

- [Download the original Travlr code](artifacts/travlr-original.zip)
- [Download the enhanced Travlr code](artifacts/travlr-enhanced.zip)

### Software Design and Engineering

I added administrator restrictions to control who can change trip information. This enhancement addressed the difference between being logged in and having permission to perform an action.

[Read the full narrative](narratives/software-design.html)

### Algorithms and Data Structures

I added trip sorting with attention to equal values, invalid entries, and preserving the original list. This enhancement helped me connect algorithm decisions to the behavior users see on the page.

[Read the full narrative](narratives/algorithms.html)

### Databases

I changed price storage to whole cents and added support for trip queries by resort and departure date range. This work connected database design with the way the application stores, retrieves, and displays information.

[Read the full narrative](narratives/databases.html)

## Enhancement Walkthrough

This additional video brings together three short walkthrough segments from my enhancement work.

<video controls preload="metadata" style="width: 100%; max-width: 960px;" aria-label="Travlr enhancement walkthrough">
  <source src="videos/Algorithms%20and%20Data%20Structure.mp4" type="video/mp4">
  Your browser does not support embedded video.
</video>

[Open or download the enhancement walkthrough](videos/Algorithms%20and%20Data%20Structure.mp4)