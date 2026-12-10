# Java Maven Jenkins Docker CI/CD Project

## About
This project demonstrates a simple Java application built using Maven and packaged with Docker.

## Technologies Used
- Java 17
- Maven
- Jenkins
- Docker
- Git and GitHub

## Project Build
Run the following command to build the project:

    mvn clean package

## Run Java Application
    java -jar target/java-maven-jenkins-docker-cicd-1.0-SNAPSHOT.jar

## Build Docker Image
    docker build -t khushi-java-app .

## Run Docker Container
    docker run --rm khushi-java-app
