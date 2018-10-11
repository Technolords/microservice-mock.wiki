Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Installations

#### Index
- [Introduction](Installations#introduction)
- [Java](Installations#java)
- [Docker](Installations#docker)

## Introduction

This page describes various ways of how to install (and/or deploy) the micro service.

## Java

This is the simplest way, where all you need is a Java 8 runtime or higher. The jar file is self containing with
all it's dependencies. An example without any parameters looks like:

```
java -jar target/microservice-mock-1.0.0.jar
```

Obviously, use the appropriate version. As for the parameters, see the [configurations](Configurations) section
of this wiki.

## Docker

In this case, the micro service is wrapped in a Docker container. The configuration is done by volumes and
environment variables. For more details see:
- https://hub.docker.com/r/technolords/mock/
 