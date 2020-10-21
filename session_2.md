# Session 2 - Building Images

A dive into the anatomy of a Dockerfile, and how to get, build and publish images

<img src="https://conetix.com.au/wp-content/uploads/2015/06/25/Docker-Dockerfiles.jpg" height="300" />

## Topics

* The Dockerfile 
* What are the layers?
* Registries and Repositories
* The main Dockerfile instructions
  * FROM
  * ENV
  * RUN
  * COPY and ADD
  * CMD and ENTRYPOINT

## Pre-Reqs

* Session 1 and/or Get Started learning modules in Docker site
* Assignment will build upon Session 1's

## Recommended reading and lectures

* [Learn Docker! Section 2 - Docker Fundamentals](https://learndocker.online/courses/2/overview/info?expandedSection=outline)
* [Rails on Docker lab](https://github.com/docker/labs/tree/master/developer-tools/ruby)
* [Docker Deep Dive Section 5 - Working with Images](https://app.pluralsight.com/course-player?clipId=2abb82d1-2e6b-4441-8cf7-d51827827dfc)

## Reference documentation

* [docker build](https://docs.docker.com/engine/reference/commandline/build/)
* [Dockerfile](https://docs.docker.com/engine/reference/builder/)

## Session content

* [Slides](https://docs.google.com/presentation/d/1bRBSZLUjJHoCSL5si4kkVsdGgs3pl80hc0IVSAByU3k/edit?usp=sharing)
* [Recording](https://us02web.zoom.us/rec/share/GOAshT538qdfbKBn4IEqYhZTf612JRQ3QgWWkrRKTbO2oI1YmbVJPFGIit24aKEM.arvZcFwbzxiL8YmC)

## Assignment

We built a very simple Dockerfile for our React Base (https://github.com/rootstrap/react-base), but it has several problems:
* Build takes a long time to start and the resulting image is very heavy. This is because we are using a large build context.
    * Add a .dockerignore file to leave node_modules and other unnecesary files out of the build context
* Build is relatively fast but container takes a long time to come up. This is because we are doing SSR compilation at runtime. It is best to do all compilation at build time.
    * Split the entrypoint ("`npm run ssr`") into its component steps -> you can check what these are in the `package.json` file. 
* Compilation during build time means we need to pass the environment variables at this stage. We need to connect our React app to the Rails API, and we cannot hardcode variables in the Dockerfile
    * Use Build Arguments to retrieve the proper value for the API endpoint during build time
* Make sure the resulting FE app can talk to the Backend!
* Look for any other improvements that can be made to this image, either in build- or launch-time, image size, security, customization capabilities, etc.

### Solution
[TBD]