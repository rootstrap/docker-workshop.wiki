# Session 5 - Optimizing Images

(Dramatically) improving the performance of our Docker workflows by making use of the build cache, optimized base images and multi-stage builds

<img src="https://miro.medium.com/max/3284/1*0NVql0UcFLTIDAEb9ucG9A.png" height="300" />

## Topics

* Why size matters
* Leveraging the build cache
* Optimal base images: Alpine distributions
* Multi-stage builds: separating build-chain from runtime
* Miscelaneous Best Practices

## Pre-Reqs

* Sessions 1-3

## Recommended reading and lectures

* [Learn Docker! Section 3 - subsection 'Optimal Images'](https://learndocker.online/courses/3/183?expandedSection=outline)
* [Learn Docker! Section 4 - subsection 'Developing with Docker'](https://learndocker.online/courses/4/267?expandedSection=outline)
* [Docker Deep Dive Section 5 - Working with Images](https://app.pluralsight.com/course-player?clipId=2abb82d1-2e6b-4441-8cf7-d51827827dfc) - esp. review the 'Images in Detail' lecture
* [Docker Deep Dive Section 6 - Containerizing an App](https://app.pluralsight.com/course-player?clipId=ad37d331-dfb3-4c9f-83cf-dc3029d0f4e8) - esp. review the 'Multi-stage Builds' lecture 

* ***BONUS*** reading: [The 12-factor App Manifesto](https://12factor.net) as an overarching philosophy when developing containerized apps. Of particular relevance to Docker images is **section 6**: Design the app to execute as (ideally one) stateless processes  

## Recommended Hands-on Demos

* [Play with Docker - Multi-Stage builds](https://training.play-with-docker.com/multi-stage/)

## Reference documentation

* [docker build](https://docs.docker.com/engine/reference/commandline/build/)
* [Docker Development Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Session content

* [Slides](https://docs.google.com/presentation/d/1k4HEc3eWfPBAm0-Sl9qXVgSDubznZtz8MA8NacVjJdE/edit?usp=sharing)
* [Recording]()

## Assignment

We'll try to generate a multi-stage Dockerfile for the React Base. More details coming soon...