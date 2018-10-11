Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Configurations

#### Index
- [Introduction](Configurations#introduction)
  - [Properties](Configurations#properties)
  - [Behaviour](Configurations#behaviour)
- [Properties overview](Configurations#properties-overview)
- [XML overview](Configurations#xml-overview)
  - Configuration of service discoveries
- [XSD](Configurations#xsd)

## Introduction

This section explains how and what can be configured.

### Properties

For native installations (pure [Java](Installations#java)) there are two ways:
- system properties
- configuration file (requires a single system property, namely a ref to the file)

For [Docker](Installations#docker) installations there is only one way:
- configuration files and Docker volume(s)

### Behaviour

This section also explains how to configure the behaviour of micro service itself.

## Properties overview

The table below shows a list of available properties (sorted by alphabet). Note that the property needs
a prefix of `-D` when used as system property. Something like:

```
java -Dprops=/var/data/mock.properties -jar target/microservice-mock-x.y.z.jar
```

Property | Example value | Remarks
---------|---------------|--------
config | `/var/data/mock-configuration.xml` | Optional but recommended, the location of the configuration file of the micro service
data | `/var/data/mock` | Optional but recommended, the location of the root folder for the resource files
port | `9999` | Optional, and defaults to 9090
props | `/var/data/mock.properties` | Optional but recommended, the location of the properties file

## XML overview

### Configuration of service discoveries

This is optional, and basically means that the micro service will register itself automatically at the
service discovery service.

Currently supported:
- Consul
- Eureka

See also:
- https://github.com/Technolords/microservice-mock/wiki/Service-discovery

## XSD

The XML will be validated against a schema, which is embedded in the jar file. For details, see here:
- https://github.com/Technolords/microservice-mock/blob/master/src/main/resources/xsd/configurations.xsd