# Docker Image Versioning Experiment

## Objective

Create a Docker image from a web application, create multiple
versions of the image, and apply Docker tags.

## Technologies Used

- Docker
- Nginx
- HTML
- CSS
- Git
- GitHub

## Docker Image Versions

Version 1:

siddhartha:v1

Version 2:

siddhartha:v2

## Docker Commands

Build Version 1:

docker build -t siddhartha:v1 .

Run Version 1:

docker run -d -p 8080:80 --name siddhartha-web siddhartha:v1

Build Version 2:

docker build -t siddhartha:v2 .

Run Version 2:

docker run -d -p 8080:80 --name siddhartha-web siddhartha:v2

## Docker Tags

docker tag siddhartha:v2 siddhartha:latest

docker tag siddhartha:v2 siddhartha:stable

docker tag siddhartha:v2 siddhartha:2026.07