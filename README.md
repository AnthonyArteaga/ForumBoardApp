# Forum Board App

A Python based web app built with Flask and MongoDB, for members of communities to interact with each other via chats, posts, and media uploads.

## Tech Stack

- **Backend:** Python / Flask
- **Database:** MongoDB
- **Frontend:** HTML, CSS, JavaScript
- **Deployment:** Docker, Docker Compose

## Getting Started

Requires Docker and Docker Compose.

From the project root, run:
```
docker-compose up --build
```

The app will be available at `http://localhost:8080`.

## Features

- User registration and login
- Post creation with image and video uploads
- Per-post chat and a like system
- IP-based rate limiting and secure auth via HttpOnly cookies