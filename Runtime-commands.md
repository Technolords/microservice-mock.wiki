Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Runtime commands

#### Index
- [Introduction](Runtime-commands#introduction)
- [Overview](Runtime-commands#overview)
  - [Config](Runtime-commands#config)
  - [Log](Runtime-commands#log)
  - [Reset](Runtime-commands#reset)
  - [Stats](Runtime-commands#stats)
  - [Stop](Runtime-commands#stop)

## Introduction

This page shows the available commands for the micro service. The idea is to query the current instance about
it's state and or alter it runtime.

## Overview

The table below shows the commands (in alphabetic order):

Command | Remarks
--------|--------
config | Show the current configuration
log | Alter the current log level
reset | Reset the statistics (of the underlying Jetty server)
stats | Report the statistics (of the underlying Jetty server)
stop | Stop the micro service

### Config

This command will show the current config, like:

```
http://localhost:9090/mock/cmd?config=current
```
    
At this moment the value is irrelevant and can be anything.

### Log

This command will change the log level, like:

```
http://localhost:9090/mock/cmd?log=off
```
    
At this moment the follow values are accepted:

- error
- warn
- info
- debug
- off

### Reset

This command will reset the statistics, like

```
http://localhost:9090/mock/cmd?reset=now
```
    
At this moment the value is irrelevant and can be anything.

### Stats

This command will report the statistics, like

```
http://localhost:9090/mock/cmd?stats=html
```
    
At this moment the value can be html or anything else. The latter will return a single line with statistics in a single line (as text).

### Stop

This command will stop the mock service, like:

```
http://localhost:9090/mock/cmd?stop=now
```
    
At this moment the value is irrelevant and can be anything.
