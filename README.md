# Task 11 – Docker Compose Multi Container Application

This project demonstrates a multi-container application using Docker Compose.

## Services

- Nginx Web Server
- MySQL Database

## Features

- Docker Compose orchestration
- Custom network
- Persistent volume
- Service dependency
- Scaling containers

## Commands Used

docker compose up -d
docker compose up -d --scale web=3
docker compose down -v
