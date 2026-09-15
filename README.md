# Spring Boot Real-Time Chat Application

A real-time chat application built using Spring Boot, WebSockets, MySQL, Redis, Docker, and AWS EC2.

## Architecture

![AWS Architecture](architecture/aws-deployment-diagram.png)

## Features

- Real-time messaging using WebSockets
- User join/leave notifications
- Dockerized deployment
- MySQL database integration
- Redis caching
- AWS EC2 hosting
- CloudWatch monitoring

## Tech Stack

- Spring Boot
- WebSocket (STOMP + SockJS)
- MySQL
- Redis
- Docker & Docker Compose
- AWS EC2
- AWS CloudWatch
- GitHub

## Deployment

Application deployed on AWS EC2 using Docker Compose.

### Containers

| Service | Port |
|----------|--------|
| Spring Boot | 8080 |
| MySQL | 3306 |
| Redis | 6379 |

## Learning Outcomes

- Linux administration
- Docker containerization
- AWS networking (VPC, Security Groups)
- CloudWatch monitoring
- Real-time application development
