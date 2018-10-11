Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Debugging

#### Index
- [Introduction](Debugging#introduction)
- [Java](Debugging#java)

## Introduction

This page shows the various ways to debug the micro service.

## Java

As the micro service uses the plain java virtual machine (JVM) as container, the standard debug options apply. This means additional CLI parameters need to be present before starting up, like:

```
java -Xdebug -Xrunjdwp:transport=dt_socket,address=50000,server=y,suspend=n -jar ...
```
    
The example above mentions address, which is basically the port a debugger can connect to (such as an IDE).