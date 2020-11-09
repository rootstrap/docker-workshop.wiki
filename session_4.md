# Session 4 - Deploying Services

Moving from a Compose file to a deployable setup in a (not-quite-yet-)Production environment, using Docker Swarm. 

<img src="https://codefresh.io/wp-content/uploads/2016/12/compose_swarm.png" height="300" />

## Topics

* An Introduction to Docker Swarm
* Defining, running, updating and scaling services with Docker
* From the Compose file to the Stack file
* Deploying distributed stacks
* A preview into Production-level orchestration 

## Pre-Reqs

* Sessions 1-3

## Recommended reading and lectures

* [Learn Docker! Section 3 - from subsection 'Docker Swarm' onwards](https://learndocker.online/courses/3/196?expandedSection=outline)
* [Docker Deep Dive Section 8 - Building a Swarm](https://app.pluralsight.com/course-player?clipId=d8106315-3005-4c79-9315-49a9c458144f) 
* [Docker Deep Dive Section 12 - Deploying in Production](https://app.pluralsight.com/course-player?clipId=d8106315-3005-4c79-9315-49a9c458144f) 

## Recommended Hands-on Demos

(nice example for a quick local deploy)
* [Docker Labs - Voting App](https://github.com/docker/labs/blob/master/beginner/chapters/votingapp.md)

(examples with a distributed cluster)
* [Swarm Tutorial](https://docs.docker.com/engine/swarm/swarm-tutorial/)
* [Play with Docker - Orchestration Hands-on Lab](https://training.play-with-docker.com/orchestration-hol/)

## Reference documentation

* [docker stack](https://docs.docker.com/engine/reference/commandline/stack/)
* [Heroku Docker Deploys](https://devcenter.heroku.com/articles/container-registry-and-runtime)

## Session content

* [Slides](https://docs.google.com/presentation/d/1bsXlnZFimpUFZ1flhAI2wvIUvHhuLhdbQgkMGsF_AzY/edit?usp=sharing)
* [Recording](https://us02web.zoom.us/rec/share/84Es6h0oYTIKbd8tJbKaLUYImMWr5m5JoH9yjUGwMe5uJkUG1nA3vf0U4uugTG9E.tjK5-11r80tKkyyO)

## Assignment
Heroku offers an easy alternative to Docker Swarm. Let's try deploying and scaling our Stack. 
For this we can follow Heroku's documentation for [deploying an app with Docker](https://devcenter.heroku.com/articles/container-registry-and-runtime). You can use RS's account (devs@rootstrap.com) to create temporary apps using free dynos and addons.

We should deploy two apps:
* For the API:
    * build, push and release the Rails Base image
    * Include a Postgres addon and validate the API can connect and run migrations against it
* For the Frontend:
    * build, push and release the React Base image
    * Include the API endpoint in its environment settings

* IMPORTANT: Keep in mind Heroku assigns a random port to each application instance, so the Dockerfiles need to be adjusted to account for this

### Solution
[TBD]