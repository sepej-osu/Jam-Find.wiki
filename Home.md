# Jam Find Wiki Overview
Here you will find information on different aspects of Jam Find's development process.

## Project Overview & Goals
### Intro
Jam Find is a web and mobile application that helps musicians connect with one another that will allow musicians to create online profiles with their relevant music related details such as the genres of music they like to play, the instruments they play and their respective skill levels, and their location. Users will be able to make and browse posts for musicians seeking other musicians for collaboration. If a user finds a post or user that they align with, they can send a message to the other person and set up a jam session if they both agree. Jam Find seeks to improve and facilitate the process that musicians have to go through to find other people to jam with by providing a dedicated platform with all the tools to meet the right musicians.

### The Problem
The problem that Jam Find addresses is that musicians and artists often struggle to find others to collaborate with. Traditional methods such as flyers, word of mouth, craigslist, or general social media groups are inefficient and do not provide useful filters. This makes it slow and frustrating to connect with the right people. The closest existing product to our proposed solution is [BandMix.com](http://bandmix.com/), but many features such as direct messaging are locked behind paywalls, making finding other people to jam with frustrating if you do not pay for the service. We aim to provide free, safe messaging plus many other features in our application.

### The solution
Jam Find aims to solve this issue by giving musicians a simple and modern platform consisting of a web application as well as mobile application so users can easily access Jam Find on the go. Users will be able to create profiles, filter searches by location, instrument, genre, and share audio and/or video samples of their music. Features such as reviews, comments, and notifications will help build trust and improve communication. Success will be measured by the number of users who join and overall satisfaction with the platform. By providing a dedicated tool for collaboration, Jam Find fills a gap in the music community. The app will make it easier for musicians to connect, learn from one another, and create together. In doing so, it will support both personal growth and professional opportunities for artists of all backgrounds


**Team Standards for Development**

A concise summary of the most important working rules for our team:

- **Team Communication Standards**
<br>Our primary communication channel is our Discord server. We will discuss all updates and issues on there. All team members are expected to review messages daily and respond within 24 hours, maintaining and supporting a collaborative, respectful and clear communication style. Team Members are also expected to update our project Trello board as they start, complete, or work on project tasks.
<br>Discord: [https://discord.gg/ErPZWvdM ](https://discord.gg/ErPZWvdM )

  
- **Coding Standards** - Language/style guides, linting, formatting, comments, etc.
  
- **Testing Plan & How to Run Tests** - What we test (unit, integration, manual checks), test data, and how to run everything.
  
- **Branching & Release** - 
 <br> We will manage our workflows using feature branches. Anytime a team member wants to work on a feature or bug, they will create a new branch off the main branch, ensuring they pull the latest changes to their local main branch. Once they are finished with their code, they will push the branch to the Jam Find repo and submit a Pull-Request.
  
- **Coding Review** - When and how our code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  
- **CI/CD** - Policy and pipeline overview.
  

**Requirements & Scope**

Jam Find's requirements in condensed form. This wiki page includes important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc).

 **System Design (with diagrams)**

 Jam Find's big picture: main parts, how they talk, data flow, key assumptions, and links to our important resources (Design Doc).

 <br> Our current system architecture consists of the following:  
>NOTE: We are currently strictly focusing on developing the web application 
  - Backend: _FastAPI_ - Handles API requests, core business logic, and coordination between the core services.
  - Frontend: _React with Vite, Chakra UI_ - Responsible for UI/UX and client-side state/context handling. Communicates with backend services and Firebase Auth via SDKs and custom API calls.
  - Database: _Google Firestore DB_ - Stores application data such as user profiles, posts, and messages using NOSQL collections, documents, and fields
  - Data Storage: _Google Firebase Storage_ - Stores user uploaded media such as photos, videos, and audio files. Controlled using authentication, firebase rules, and backend logic.
  - Authentication: _Google Firebase Authentication_ - Facilitates safe user registration, login and token management for authenticating requests.
><br> <p align="center">System Architecture Diagram:</p>
>
>![jam find system](https://github.com/user-attachments/assets/d7b5c124-591b-4c14-a464-1cb995bdbb5a)


**Developer Setup & Project Conventions**

Step-by-step: how to get the code, set it up, run it, and where things live in the repo.

**Decision Log (short design notes)**

Small entries with: the question, options, the choice, and why (date + owner).

**Release Plan & Notes (milestones/demos)**

For each milestone: what’s new, how to try it, and known issues.

**Handoff, Reflection, and Future Work**

Limits of the current build and tips for the next team.

**Observability**

Logging, metrics, tracing; what to check first when things break in Jam Find.

**Meeting Notes & Decisions Log**

Quick summaries and action items

**Data Model & Schemas**

Jam Find's ERD