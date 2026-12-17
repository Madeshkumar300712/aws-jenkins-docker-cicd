# Automated Web Application Deployment Using AWS EC2,
# Jenkins and Docker

## Project Overview

This project demonstrates an automated CI/CD pipeline
using AWS EC2, Jenkins, Docker, GitHub and Nginx.

Whenever a developer pushes code changes to GitHub,
Jenkins automatically builds a Docker image and deploys
the updated application.

## Technologies Used

- AWS EC2
- Amazon Linux
- Jenkins
- Docker
- Git and GitHub
- Nginx
- Linux

## Architecture

Developer
    |
    v
GitHub Repository
    |
    v
GitHub Webhook
    |
    v
Jenkins CI/CD Pipeline
    |
    v
Docker Image Build
    |
    v
Docker Container
    |
    v
Nginx Reverse Proxy
    |
    v
Web Application

## Features

- Automated CI/CD deployment
- GitHub webhook integration
- Docker containerization
- Nginx reverse proxy
- Linux server administration
- Application monitoring

## Deployment

The application runs inside a Docker container
on an Amazon Linux EC2 instance.

Nginx acts as a reverse proxy and forwards
HTTP requests to the Docker application.

## Author

Madesh Kumar V
