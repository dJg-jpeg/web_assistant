# Web Assistant

A personal assistant web application built with Django: a contact book, notes with tags, a personal file manager and a news feed collected by a Scrapy spider. Each user has their own account and data.

Team project (2022), built with two other developers. I was the main contributor.

## Features

- **User accounts**: registration, login and logout; all data is private to the logged-in user
- **Contact book**: contacts with birthday, email, address and multiple phone numbers; add, edit and delete each field
- **Notes**: notes with descriptions, tags and a done/not done status
- **File manager**: upload, download and delete files; files are sorted automatically into categories (video, audio, images, archives, documents, other) by extension and stored per user
- **News**: a Scrapy spider, run as a Django management command, collects the latest headlines from DW and saves them to the database

## Tech stack

Python · Django · PostgreSQL · Scrapy · Docker / Docker Compose · HTML/CSS

## Project structure

```
src/
├── contact_book/   # Contacts and phone numbers
├── note_book/      # Notes and tags
├── file_manager/   # Per-user file storage with categories
├── news/           # News list model and view
├── users/          # Registration and authentication
├── scraper/        # Scrapy spider + `crawl` management command
├── templates/      # HTML templates
├── static/         # CSS and images
├── Dockerfile
└── docker-compose.yml
```

## Deployment

The project is containerized with Docker Compose as three services: the Django server, a PostgreSQL database, and a one-off container that runs the news spider. Database credentials are read from a `.env` file.
