# Overview

This page explains how to set up the JamFind project and the basic rules the team follows when working on the code.

## Technology Stack

* Backend uses FastAPI with Python

* Frontend uses React

* Database uses SQLite

* Docker is used for local development

* Tabler is used for the user interface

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

SQLite data is saved using a Docker volume, so data is not lost.

## Coding Conventions

* Use clear and readable variable names

* Keep functions small

* Comment code when logic is not obvious

* Follow existing project structure

## Branching and Collaboration

* The main branch contains stable code

* Feature work is done in separate branches

* Pull requests are used before merging

## Testing

* Manual testing is used for MVP features

* Core user flows are tested before demos