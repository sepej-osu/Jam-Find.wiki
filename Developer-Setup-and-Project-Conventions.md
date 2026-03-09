# Developer Setup & Project Conventions

Owner: TBD | Last updated: 2026-03-09 | Status: Active

## Overview

This page explains how to set up the JamFind project and the basic rules the team follows when working on the code.

## Required Programs

* Git

* Docker Desktop

* A code editor such as VS Code

* A web browser

## Optional but Helpful Programs

* Python 3 if running backend without Docker

* Node.js and npm if running frontend without Docker

* Postman or Insomnia for testing API endpoints

## Technology Stack

* Backend uses FastAPI with Python

* Frontend uses React

* Database through Firebase

* Media storage through Firebase

* Docker is used for local development

# Important Links

* Repository: https://github.com/sepej-osu/Jam-Find

* Wiki: https://wiki.jamfind.com

* Task Board: https://tasks.jamfind.com (private)

* Project Site: https://jamfind.com (currently points to repository)

## How to Clone the Repo

1. Open a terminal

2. Run the following command: git clone https://github.com/sepej-osu/Jam-Find.git

3. Change into the project folder: cd Jam-Find

## Repository Structure

* backend folder contains the FastAPI app and database logic

* frontend folder contains the React app

* docker-compose.yml runs the full system

## Running the Project with Docker

1. Install Docker and make sure it is running

2. Open a terminal in the project root folder

3. Run the following command: docker compose up --build -d

4. The frontend runs on port 3000

5. The backend API runs on port 8000

## Coding Conventions

* Use clear, descriptive variable names.
* In Python, use snake_case for variables and follow Pydantic conventions. When saving to Firestore, use CamelCase aliases.
* Keep functions focused and concise.
* Place utility functions in the `util` folder and services in the `services` folder.
* Keep business logic out of backend models; use FastAPI validation in models.
* Add comments to explain any non-obvious logic.
* Always follow the existing project structure for files and folders.

## Branching and Collaboration

* The main branch contains stable code

* Feature work is done in separate branches

* Pull requests are used before merging

## Testing

* Manual testing is used for MVP features

* Core user flows are tested before demos

* API endpoints can be tested using Postman or a browser