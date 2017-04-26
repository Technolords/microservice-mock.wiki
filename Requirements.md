Back to [home](https://github.com/Technolords/microservice-mock/wiki)

# Requirements

#### Index
- [Introduction](Requirements#introduction)
- [Glossary](Requirements#glossary)
- [Role: System](Requirements#role-system)
- [Role: User](Requirements#role-user)
- [Data: configuration file](Requirements#data-configuration-file)
- [Data: response file](Requirements#data-response-file)
- [References](Requirements#references)

## Introduction
The requirements are written according the SMART notation.

## Glossary
The table below explains the glossary used in the requirements.

Term | Explanation
-----|------------
API | Stands for Application Programming Interface, a good API makes it easier to develop a computer program by providing all the building blocks, which are then put together by the programmer. See also [wikipedia](https://en.wikipedia.org/wiki/Application_programming_interface).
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
    <td colspan="3">The system should be able to &lt;initialize> with a local &lt;configuration file> when it starts</td>
    <td>SYS-1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;initialize> = &lt;validate> against a &lt;well defined format></td>
    <td>SYS-1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;validate> = abort start when configuration file is not valid</td>
    <td>SYS-1.1.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;well defined format> = schema specification, also known as XSD</td>
    <td>SYS-1.1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td width="10%"></td>
    <td>&lt;well defined format> = bundled within micro service as static reference</td>
    <td>SYS-1.1.3</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;initialize> = deploy REST operations when configuration file is valid</td>
    <td>SYS-1.2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;configuration file> = see definition <a href="https://github.com/Technolords/microservice-mock/wiki/Requirements#data-configuration-file">here</a></td>
    <td>CONFIG-1, STORE-2, STORE-3</td>
  </tr>
  <tr>
    <td colspan="3">The system should provide a &lt;REST API> after it starts</td>
    <td>SYS-2</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;REST API> = support of specific commands</td>
    <td>SYS-2.1</td>
  </tr>
  <tr>
    <td width="10%"></td>
    <td colspan="2">&lt;REST API> = SYS-1.2</td>
    <td>SYS-2.2</td>
  </tr>
</table>

## Role: User
See also [use case](Use-cases#role-user)

<table>
  <tr>
    <th colspan="3">Functional requirements</th>
    <th>Reference</th>
  </tr>
</table>

## Data: configuration file

## Data: response file

## References
The following reference are noteworthy, ordered by alphabet:

URL | Description
----|------------

