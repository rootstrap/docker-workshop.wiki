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
Two different assignments for this one. Do either one, or both for bonus credit :)

### Run Docker Swarm in the Cloud 

1. You can pick the `docker-stack.yml` file in the [session 4 folder](https://github.com/rootstrap/docker-workshop/tree/main/session_4), and try it locally - Remember to set your Docker daemon to Swarm mode. The `stack_launch.sh` script shows a way to execute it and then run the DB migrations (without knowing the rails container name in advance).
2. The next step is to try this on a proper cluster. For this we need to provision a couple Linux servers in the cloud.
IF you never did this, here's two easy options:
* Setup an account in [Digital Ocean](https://try.digitalocean.com/freetrialoffer/?utm_campaign=amer_brand_kw_en_cpc&utm_adgroup=digitalocean_exact_bmm&_keyword=%2Bdigitalocean&_device=c&_adposition=&utm_medium=cpc&utm_source=google&gclid=CjwKCAiAtK79BRAIEiwA4OskBiFxFiMXvF-f8HiVhbKEJE8cAjXbcCCsmTGlzqpIFKYWm0h7sz1b9RoC_jwQAvD_BwE) (it asks for a credit card but it won't charge it while the initial $100 is not spent). Here's a [Quickstart guide](https://www.digitalocean.com/docs/droplets/quickstart/) for creating VMs (Droplets).  
* Ask for access to RS's AWS Sandbox account and provision two EC2 instances with public IPs: you can follow this [Getting Started guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
3. Connect via SSH to your instances and install Docker 
4. Initialize a Swarm. Pick one of the nodes as manager to run `docker swarm init` and use the generated token on the other to connect it as a worker (`docker swarm join`)
5. Clone the workshop repo to get the stack and environment files and run `docker stack deploy`

### Deploy apps in Heroku

Heroku offers a less flexible but easier alternative to Docker Swarm. Let's try deploying and scaling our Stack. 
For this we can follow Heroku's documentation for [deploying an app with Docker](https://devcenter.heroku.com/articles/container-registry-and-runtime). You can use RS's account (devs@rootstrap.com) to create temporary apps using free dynos and addons.

We should deploy two apps:
* For the API:
    * build, push and release the Rails Base image
    * Include a Postgres addon and validate the API can connect and run migrations against it
* For the Frontend:
    * build, push and release the React Base image
    * Include the API endpoint in its environment settings

* IMPORTANT: Keep in mind Heroku assigns a random port to each application instance, so the Dockerfiles need to be adjusted to account for this
