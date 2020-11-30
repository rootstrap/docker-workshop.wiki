# Session 6 - Tooling and Debugging

A recap of techniques and tooling for troubleshooting and managing our dockerized apps, including a demo of the Visual Studio Code extension for Docker

<img src="https://miro.medium.com/max/1200/0*BvwhA2Qbw3sjItZ1.jpg" height="300" />

## Topics

* Logging strategies
* Common debug techniques
* Docker plugins
* Capturing Container-level metrics 
* Visual Studio Code Docker extension demo
* What to learn next? 

## Pre-Reqs

* Sessions 1-5

## Recommended lectures

* [Learn Docker! Section 4 - Adopting Docker](https://learndocker.online/courses/4/overview/info?expandedSection=outline)
* [Debugging Tips](https://www.youtube.com/watch?v=qCCj7qy72Bg)
* [Demo of VS Code for Docker](https://www.youtube.com/watch?v=sUZxIWDUicA)

## Reference Documentation

* [Docker Logging](https://docs.docker.com/config/containers/logging/configure/)
* [docker scan](https://docs.docker.com/engine/scan/)
* [Docker plugin system](https://docs.docker.com/engine/extend/)
* [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
* [Visual Studio Code Docker extension](https://code.visualstudio.com/docs/containers/overview)
* [cAdvisor](https://hub.docker.com/r/google/cadvisor/)
* [NewRelic and Docker](https://newrelic.com/partner/docker)

## Session Content

* [Slides](https://docs.google.com/presentation/d/1E2jkNthZ4Dx3xKw1zxvyv_kdXjMwwCMlNuq-AdUinLE/edit?usp=sharing)
* [Recording](https://us02web.zoom.us/rec/share/rQW1zhfQtErx0TyiE4S1hJ4t6O1WgwycOReRgQsQS2PL3r4n0uTmWSjvqLz2RQsy._dxgaaQIyb7a7Wr1)

## Assignment

Debug the Rails Base running on a container from VSCode. We should:
* Install the Ruby and Docker extensions in VSCode
* Include the `ruby-debug-ide` gem in the Gemfile
* Create a 'debug' stage in the multistage Dockerfile from the previous session, and build it
* Setup a `launch.json` file for VSCode pointing to the port exposed by the debugger
* Launch a container selecting the 'Listen for rdebug-ide' option in the debug panel

***If you do not use VSCode***, try figuring out how to run the same from your IDE of choice!