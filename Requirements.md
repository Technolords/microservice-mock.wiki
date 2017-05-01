Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Requirements

#### Index
- [Introduction](Requirements#introduction)
- [Glossary](Requirements#glossary)
- [Role: System](Requirements#role-system)
- [Role: User](Requirements#role-user)
- [Data: properties file](Requirements#data-properties-file)
- [Data: configuration file](Requirements#data-configuration-file)
- [Data: resource file](Requirements#data-resource-file)
- [References](Requirements#references)

## Introduction
The requirements are written according the SMART notation.

## Glossary
The table below explains the glossary used in the requirements.

Term | Explanation
-----|------------
API | Stands for Application Programming Interface, a good API makes it easier to develop a computer program by providing all the building blocks, which are then put together by the programmer. See also [wikipedia](https://en.wikipedia.org/wiki/Application_programming_interface).
JVM | The Java Virtual Machine. See also [wikipedia](https://en.wikipedia.org/wiki/Java_virtual_machine).
REST | In a RESTful Web service, requests made to a resource's URI will elicit a response that may be in XML, HTML, JSON or some other defined format. See also [wikipedia](https://en.wikipedia.org/wiki/Representational_state_transfer).
SMART | Means: Specific, Measurable, Attainable, Relevant and Time-bound. See also [wikipedia](https://en.wikipedia.org/wiki/SMART_criteria).

## Role: System
See also [use case](Use-cases#role-system)

<table>
  <tr>
    <th colspan="3">Functional requirements</th>
    <th>Reference</th>
  </tr>
  <tr>
    <td colspan="3">The system should be able to &lt;recognize> runtime &lt;parameter>s when it starts</td>
    <td>SYS-1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;recognize> = provided as -D argument for the JVM</td>
    <td>SYS-1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;recognize> = provided as key value pair in a &lt;properties file>. This value will override any value provided as -D (see also SYS-1.1)</td>
    <td>SYS-1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;properties file> = see definition <a href="https://github.com/Technolords/microservice-mock/wiki/Requirements#data-properties-file">here</a></td>
    <td>PROP-1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;parameter> = props (key), where it's value represents a path to a properties file. This key is optional.</td>
    <td>SYS-1.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;parameter> = config (key), where it's value represents a path to a configuration file. If this value is not provided, the micro service will fall back to it's internal configuration for demo purposes.</td>
    <td>SYS-1.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;parameter> = data (key), where it's value represents a path to a data folder, where all the resources reside for the responses. If this value is not provided, the micro service will fall back to it's internal resources for demo purposes.</td>
    <td>SYS-1.5</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;parameter> = port (key), where it's value represents the port number the micro service will be listening to.</td>
    <td>SYS-1.6</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;parameter> = log4j.configurationFile (key), where it's value represents a path to a log4j configuration file. This key is optional, and when omitted the micro service will fall back to an embedded configuration file.</td>
    <td>SYS-1.7</td>
  </tr>
  <tr>
    <td colspan="3">The system should be able to &lt;initialize> with a local &lt;configuration file> when it starts</td>
    <td>SYS-2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;initialize> = &lt;validate> against a &lt;well defined format></td>
    <td>SYS-2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;validate> = abort start when configuration file is not present</td>
    <td>SYS-2.1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;validate> = abort start when configuration file is not valid</td>
    <td>SYS-2.1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;well defined format> = schema specification, also known as XSD</td>
    <td>SYS-2.1.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;well defined format> = bundled within micro service as static reference</td>
    <td>SYS-2.1.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;initialize> = deploy REST operations when configuration file is valid</td>
    <td>SYS-2.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;configuration file> = see definition <a href="https://github.com/Technolords/microservice-mock/wiki/Requirements#data-configuration-file">here</a></td>
    <td>CONFIG-1</td>
  </tr>
  <tr>
    <td colspan="3">The system should provide a &lt;REST API> after it starts</td>
    <td>SYS-3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;REST API> = contains a command operation</td>
    <td>SYS-3.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;REST API> = contains all configured operations, see SYS-2.2</td>
    <td>SYS-3.2</td>
  </tr>
  <tr>
    <td colspan="3">The system should provide a &lt;response> when it finds a &lt;match></td>
    <td>SYS-4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = stream content from a &lt;resource file> when it is not cached</td>
    <td>SYS-4.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;resource file> = see definition <a href="https://github.com/Technolords/microservice-mock/wiki/Requirements#data-resource-file">here</a></td>
    <td>RESOURCE-1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = added to cache when it is not cached</td>
    <td>SYS-4.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = stream content from cache when it is cached</td>
    <td>SYS-4.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = delay the streaming if configured, see CONFIG-2.3.2</td>
    <td>SYS-4.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = &lt;generate an error> if configured, see CONFIG-2.3.3</td>
    <td>SYS-4.5</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;generate an error> = when error rate is smaller or equal than the generated random number (1-100). See also CONFIG-2.3.3.1</td>
    <td>SYS-4.5.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;generate an error> = respecting error code, see CONFIG-2.3.3.2</td>
    <td>SYS-4.5.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;response> = generate custom content type when specified. See also CONFIG-2.3.4</td>
    <td>SYS-4.6</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;match> = exactly the same as the configured URI when it does not contain a wild card, see CONFIG-2.2.1</td>
    <td>SYS-4.7</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;match> = matches the regular expression when it does contain a wild card, see CONFIG-2.2.2</td>
    <td>SYS-4.8</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;match> = URI is not equals to /mock/cmd as that is reserved for handling commands</td>
    <td>SYS-4.9</td>
  </tr>
</table>

## Role: User
See also [use case](Use-cases#role-user)

<table>
  <tr>
    <th colspan="3">Functional requirements</th>
    <th>Reference</th>
  </tr>
  <tr>
    <td colspan="3">The system should execute a &lt;command> when it finds a &lt;match></td>
    <td>USER-1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;match> = URI is equals to /mock/cmd as that is reserved for handling commands. See also SYS-3.1</td>
    <td>USER-1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;match> = URI contains request query parameter (i.e. ?key=value)</td>
    <td>USER-1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;command> = config, which will re-configure the running instance with the provided value. The value represents a path to the configuration file. See CONFIG-1</td>
    <td>USER-1.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;command> = log, which will re-configure the verbosity of the logging framework used. The value can be: ERROR, WARN, INFO, DEBUG or OFF</td>
    <td>USER-1.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;command> = stats, which will report the statistics gathered by the used web container. The stats will be reported in HTML format when the value is equal to html</td>
    <td>USER-1.5</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;command> = reset, which will reset the statistics</td>
    <td>USER-1.6</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;command> = stop, which will terminate the mock service</td>
    <td>USER-1.7</td>
  </tr>
</table>

## Data: properties file

Reference | Requirement
----------|------------
SYS-1.2 | &lt;recognize> = provided as key value pair in a &lt;properties file>. This value will override any value provided as -D 	

<table>
  <tr>
    <th colspan="4">Functional requirements</th>
    <th>Reference</th>
  </tr>
  <tr>
    <td colspan="4">&lt;properties file> = configurable file name and location</td>
    <td>PROP-1</td>
  </tr>
  <tr>
    <td colspan="4">&lt;properties file> = Text file with &lt;key>-value pairs</td>
    <td>PROP-2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;key> = port, see also SYS-1.6</td>
    <td>PROP-2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;key> = config, see also SYS-1.4</td>
    <td>PROP-2.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;key> = data, see also SYS-1.5</td>
    <td>PROP-2.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;key> = log4j.configurationFile, see also SYS-1.7</td>
    <td>PROP-2.4</td>
  </tr>
</table>

## Data: configuration file

Reference | Requirement
----------|------------
SYS-1 | The system should be able to initialize with a local &lt;configuration file> when it starts

<table>
  <tr>
    <th colspan="4">Functional requirements</th>
    <th>Reference</th>
  </tr>
  <tr>
    <td colspan="4">&lt;configuration file> = configurable file name and location</td>
    <td>CONFIG-1</td>
  </tr>
  <tr>
    <td colspan="4">&lt;configuration file> = XML file with &lt;single> and &lt;grouped> &lt;configuration definition>s</td>
    <td>CONFIG-2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;configuration definition> = contains a HTTP &lt;request type></td>
    <td>CONFIG-2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;request type> = GET, POST, PUT, DELETE, ...</td>
    <td>CONFIG-2.1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;configuration definition> = contains an &lt;URI> to bind the REST API on</td>
    <td>CONFIG-2.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;URI> = a path starting with a forward slash, i.e. '/', such as /test/1</td>
    <td>CONFIG-2.2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;URI> = may contain wildcards. i.e. '*', such as /test/*</td>
    <td>CONFIG-2.2.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;single> = contains a &lt;resource definition> that represents the response associated with the URI</td>
    <td>CONFIG-2.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;resource definition> = relative path to a resource file containing the verbatim response</td>
    <td>CONFIG-2.3.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;resource definition> = may contain a &lt;delay> configuration</td>
    <td>CONFIG-2.3.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;delay> = in milli seconds</td>
    <td>CONFIG-2.3.2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;resource definition> = may contain a &lt;error> configuration</td>
    <td>CONFIG-2.3.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;error> = contains error rate in percentage</td>
    <td>CONFIG-2.3.3.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;error> = contains error code (HTTP status such as 500, 404, ...)</td>
    <td>CONFIG-2.3.3.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;resource definition> = may contain a &lt;content-type> configuration</td>
    <td>CONFIG-2.3.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;content-type> = HTTP content-type aka mime-type (such as application/json)</td>
    <td>CONFIG-2.3.4.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;grouped> = may contain &lt;namespaces></td>
    <td>CONFIG-2.4</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;namespaces> = a &lt;namespace> is typically used in XML files</td>
    <td>CONFIG-2.4.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;namespace> = contains a prefix</td>
    <td>CONFIG-2.4.1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;namespace> = contains a URL</td>
    <td>CONFIG-2.4.1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="3">&lt;grouped> = contains a list of entries with a &lt;matcher> and a resource definition per entry</td>
    <td>CONFIG-2.5</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;matcher> = xpath expression when the body is in XML format</td>
    <td>CONFIG-2.5.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td colspan="2">&lt;matcher> = jsonpath expression when the body is in Json format</td>
    <td>CONFIG-2.5.2</td>
  </tr>
</table>

## Data: resource file

Reference | Requirement
----------|------------
SYS-4.1 | &lt;response> = stream content from a &lt;resource file> when it is not cached

<table>
  <tr>
    <th colspan="4">Functional requirements</th>
    <th>Reference</th>
  </tr>
  <tr>
    <td colspan="4">&lt;resource file> = configurable file name and location</td>
    <td>RESOURCE-1</td>
  </tr>
  <tr>
    <td colspan="4">&lt;resource file> = contains text, which can be of any type. See also SYS-4.6</td>
    <td>RESOURCE-2</td>
  </tr>
</table>

## References
The following reference are noteworthy, ordered by alphabet:

URL | Description
----|------------

