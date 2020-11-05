# Session 3 - Docker Compose 

An introduction to Docker Compose, the standard tool for defining and running multi-container applications

<img src="https://miro.medium.com/max/3840/1*dWH_BbBIrqpsAxYbLpvpdA.png" height="300" />

## Topics

* Intro: A brief recap of where Compose came from and where it is today
* The anatomy of a compose file
    * version
    * services
        * container specification
        * env vars
        * dependencies
    * networks
    * volumes
* Compose for deployment

## Pre-Reqs

* Sessions 1-2 and/or Get Started learning modules in Docker site
* Assignment will build upon Session 2's

## Recommended reading and lectures

* [Getting Started with Compose](https://docs.docker.com/compose/gettingstarted/)
* [Learn Docker! Section 3 - Utilizing Docker - Running Containers](https://learndocker.online/courses/3/170?expandedSection=outline)

### Recommended Hands-on Demos

* [Dockerlabs Demo - Voting App](https://github.com/collabnix/dockerlabs/tree/master/play-with-docker/example-voting-app)

## Reference documentation

* [docker compose](https://docs.docker.com/compose/compose-file/)
* [Cheatsheet](https://dockerlabs.collabnix.com/docker/cheatsheet/)
* [Simple Cheatsheet](https://devhints.io/docker-compose/)

## Session content

* [Slides](https://docs.google.com/presentation/d/10UuGUJmHJxbMx-uGRd85wkdKhNImCZWFUzevmeiNAio/edit?usp=sharing)
* [Recording](https://us02web.zoom.us/rec/share/odxGGkytO0UyRuEg7GnmGiuU6WEencms39xe1r2HjSMgALVXoX1kfpzLWnrM-U-s.TbOMFUFQ0VrCG39e)

## Assignment
Build your own Compose file for the stack shown in class, with a few improvements:

* Define 4 services:
    * Postgres: use official image and specify a custom username/dbname and password
    * Redis: use official image
    * Rails API: use RS's public image in rootstrap/rails-base, expose port 3000
    * React FE: build image from session 2's code and Dockerfile, expose port 8080
* Have each service read its environment variables from local .env files
* Define custom docker networks so that FE can talk only to API, and API can also talk to Redis and Postgres
    * Make sure API can resolve the DB hostname without using the local path and instance id (compose will start it as {folder name} _ {container_name} _ {container_#})
* Have API start only after Postgres and Redis are up, and FE start after API
* Run DB migrations from the Rails instance 
* After launching, scale both the API and FE services to have several instances each
    * Since we are running on a single host and mapping host ports, we need to map them so there won't be port conflicts when using multiple instances of the same image.

### Solution
[session 3 folder](https://github.com/rootstrap/docker-workshop/tree/main/session_3)