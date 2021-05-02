# Project Management

### Table of contents:
* [Tasks management](#tasks-management)
  * [Definition](#definition)
  * [Prioritization](#prioritization)
  * [Scheduling](#scheduling)
* [Traceability](#Traceability)
* [Documents and diagrams management](#Documents-and-diagrams-management)

## Tasks management
### Definition
A task is represented as an issue.

### Prioritization
Priorities are represented as labels applied on the task's issues.
Each priority label is named `priority- <priority>`\
where `<priority>` is the actual priority class (in lowercase). For example `priority- low`.\
There are multiple priority classes:
* **Low**
* **Mid**
* **High**
* **Critical** (Has to be handled ASAP)

### Scheduling
Each version tasks will be partitioned to multiple milestones, each has it's own deadline.\
Thus, tasks have gross estimates on their completion deadline.\
If further tuning is needed, it can be specified in the first line of the task's issue description\
using the following format: `Due Date: DD/MM/YYYY`

***

## Traceability
* Every requirement  will be saved as an issue
* Every use case will reference it's requirements
* Every requirement will reference it's use cases
* If a task is implements a specific requirement it will reference it.
* Every commit and pull request will link a use case if possible
* Every important class or function will refence a use case in the following format:
  `//use case id : link to issue`

For easy search in code
* Tracking table - requirement number, use cases ids, tests, code classes and functions.
* Each task will belong to a milestone and will be labeled according to priority- low, mid, high, critical, if task's due date is earlier than milestone's it will be written on the first line in the description- due date: dd/mm/yyyy
* In tracking table there will be a link to the relevant requirement issue and use case issue.
* Each use case issue will include the use case description and acceptance test table.
* Add links to wiki - class diagram, archi diagram, original requirement document, glossary
* Use case id: manually incremented counter, deletion of use case will not change the counter or id of other use cases
* Glossary will be a wiki page arranged by category, table of contents
* Commit documents such as the class and architecture diagrams in the end of each version (or even sometimes mid version if desired)
* Tag the last commit at the end of each release, marking the end of a version

***

## Documents and diagrams management

* [Architecture Diagram](https://app.diagrams.net/#G1b0PAvgWk67sDrSV6EiUz8-0T90tZG0RS)
* [Class Diagram (White)](https://drive.google.com/file/d/1UU_OYvZ3zd-_uJ8EjmepWBMQiJHIOYFc/view)
* [Glossary](https://github.com/aviferdman/Workshop-on-Software-Engineering-Project/wiki/Glossary)
* [Correctness Constraints](https://github.com/aviferdman/Workshop-on-Software-Engineering-Project/wiki/Correctness-Constraints)
* [Login StateChart](https://drive.google.com/file/d/1fG7DMU3v3qYsbh9ezIelFHlVFMFxh6k6/view?usp=sharing) 
* [Assign Shop Manager StateChart](https://drive.google.com/file/d/1US7SViHn6QmXoU_5EdAmFDoOUJtVBVGM/view?usp=sharing) 
* [UI specification document](https://github.com/aviferdman/Workshop-on-Software-Engineering-Project/wiki/UI-Specification-Document)

***
