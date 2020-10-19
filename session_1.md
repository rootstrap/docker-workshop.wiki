# Session 1 - Docker 101

A very quick recap of all the major concepts around containers and why it is important to learn Docker
 
<img src="https://miro.medium.com/max/1920/1*YlNz_cp1Hxdh2RhJF0Dh_w.png" height="300" />

## Topics

* What are containers? 
* Why Docker?
* Basic architecture components
* Running containers
* Connecting to containers
* Mounting storage
* Communicating containers

## Pre-Reqs

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop)

## Recommended reading and lectures

* [docker.com Quickstart - Orientation and Setup](https://docs.docker.com/get-started/)
* [Learn Docker! Section 2 - Docker Fundamentals](https://learndocker.online/courses/2/overview/info?expandedSection=outline)

## Reference documentation
* [docker run](https://docs.docker.com/engine/reference/run/)
* [docker exec](https://docs.docker.com/engine/reference/commandline/exec/)
* [docker inspect](https://docs.docker.com/engine/reference/commandline/inspect/)

## Session content
* [Slides](https://docs.google.com/presentation/d/1pOQBuXkJH-aArHWwV5yrkvXA0x4CN4e8PLduiSP_61Y/edit?usp=sharing)
* [Zoom Recording](https://us02web.zoom.us/rec/share/zu3DkY1bDeyo-2x8DhQRVkZfq7NmPWu9uKd8XLwxN0FiLial34AqTG8jKa5T9RbD.DsUhxH6nklPFgmIL)


## Assignment

Launch a local dev environment using the Rails API base along with a Postgres DB. 
* The RS Rails API base can be pulled from Docker Hub: https://hub.docker.com/r/rootstrap/rails-base
* For Postgres and Redis we can also use the latest official versions in Docker Hub
* The API container needs to be able to resolve the DB hostname, and authenticate with it (using environment variables)
* The API needs to expose a port in our locahost so we can reach the app.
* We want to be able to persist data, so the Postgres container should mount a local folder as its data folder. In order to validate this we can perform changes through the Rails container (db migrations, creating an admin user), then kill and recreate both containers.

### [Solution](https://github.com/rootstrap/docker-workshop/tree/main/session%201)