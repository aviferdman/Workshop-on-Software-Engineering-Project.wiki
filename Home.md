# Project Management

### Table of contents:
* [Tasks management](#tasks-management)
  * [Definition](#definition)
  * [Prioritization](#prioritization)
  * [Scheduling](#scheduling)
* Traceability
* Documents and diagrams management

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
using the following format: `Due Date: dd/MM/yyyy`

***

Traceability in project:
* every requirement  will be saved as an issue
* every use case will reference it's requirements
* every requirement will reference it's use cases
* if a task is implements a specific requirement it will reference it.
* every commit and pull request will link a use case if possible
* every important class or function will refence a use case in the following format:

//use case id : link to issue

for easy search in code
* Tracking table- requirement number, use cases ids, tests, code classes and functions.
* each task will belong to a milestone and will be labeled according to priority- low, mid, high, critical, if task's due date is earlier than milestone's it will be written on the first line in the description- due date: dd/mm/yyyy
* in tracking table there will be a link to the relevant requirement issue and use case issue.
* each use case issue will include the use case description and acceptance test table.
* add links to wiki- class diagram, archi diagram, original requirement document, glossary
* use case id: manually incremented counter, deletion of use case will not change the counter or id of other use cases
* glossary will be a wiki page arranged by category, table of contents
* commit documents such as the class and architecture diagrams in the end of each version (or even sometimes mid version if desired)
* tag the last commit at the end of each release, marking the end of a version