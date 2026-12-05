# CI-CD-Pipeline-with-GitHub-Actions-Docker
Objective: Set up a full CI/CD pipeline that builds a Docker image, runs tests, and deploys locally.

# Tools: 
GitHub Actions, Docker, Docker Hub (free), Minikube or local VM

# Mini Guide:
1. Write a Dockerfile and docker-compose.yml.
2. Configure GitHub Actions to run tests, build the image, and push to Docker Hub.
3. Use Minikube or a local VM to pull and run the image.

# Deliverables:
1. GitHub repo with workflows
2. Docker image link
3. CI/CD workflow results
4. Screenshots of the deployed app

# Implementation
1. Created a route-based python project with test cases.
2. Issued Docker-compose.yml and Dockerfile to check application workling locally.
3. Created cicd.yaml for github actions to automate pytest cases for the application and build Docker image. The newly-build docker image was pushed to Dockerhub Repository with latest tag.
4. Once the Github CI/CD Pipeline was achieved successfully, the new image was locally pulled using "docker pull" and tested in local enviroment.

# Author :
Shraddha Saknure
