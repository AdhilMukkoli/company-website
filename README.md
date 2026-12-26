
# NovaTech - Company Landing Page

## Project Overview

NovaTech is a modern, responsive company landing
page developed using HTML5 and CSS3.

This project demonstrates an automated CI/CD
pipeline using Jenkins, Docker and AWS EC2.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- GitHub
- Jenkins
- Jenkins Agents
- Docker
- Docker Hub
- Nginx
- HTML5
- CSS3

## Project Structure

company-website/
|
|-- index.html
|-- style.css
|-- Dockerfile
|-- Jenkinsfile
|-- README.md

## Application Features

- Responsive navigation bar
- Home section
- About Us section
- Three service cards
- Why Choose Us section
- Contact section
- Professional footer

## Docker Implementation

Docker packages the website into a container
using the official Nginx Alpine image.

The Dockerfile copies the website files into:

/usr/share/nginx/html/

Container port: 80

## CI/CD Pipeline

The project uses three separate Ubuntu EC2 servers.

### 1. Jenkins Server
- Manages the CI/CD pipeline.
- Connects to GitHub.
- Controls both Jenkins agents.

### 2. Build Server
- Fetches source code from GitHub.
- Builds the Docker image.
- Logs in to Docker Hub.
- Pushes the image to Docker Hub.

### 3. Deployment Server
- Pulls the latest Docker image.
- Stops and removes the old container.
- Runs the new container.
- Verifies the deployment.

## Deployment Configuration

Application container port: 80

Host port: 9090

Access URL:

http://DEPLOYMENT-PUBLIC-IP:9090

## Project Objective

To automate website building and deployment
using Jenkins CI/CD with separate build and
deployment servers.
