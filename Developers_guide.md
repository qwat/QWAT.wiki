# qWAT developer's guide

## Prerequisites

In order to develop for qWAT, the following skills may be required : 
- Good general knowledge of GIS
- Good general knowledge of QGIS
- Skills in relational databases and PostgreSQL/PostGIS specifically
- Skills in Python

- TODO : complete

## Environment

- You will need to [[install and configure Git and GitHub|qDG_git_github]]
- TODO . Code editor
- ...

## qWAT architecture

- Describe here various parts of qWAT
- Describe relation to other projects ( plugins, qgis core)

## Roles

- *Commiters* have access to qWAT code repositories and can push to them. It means they control the evolution of the software
- *contributors* can provide information, code, documentation to the project. They do not have direct access for modifications and must go through the *commiters* to get their modifications applied. See the [[Contributors_guide]] for more information and processes.
- The *release manager* is in charge of deciding when a new version of the software is published, and to actually publish the release. Current release manager for qWAT is [Denis Rouzaud](https://github.com/3nids)

## Release cycles and versioning

New releases for qWAT are published on a regular basis, but non-fixed frequency. The *release manager* decides when a new version is published.

Version numbers follow as much as possible the [semantic versioning approach](http://semver.org)

### Release process

The release process for qWAT is the following : 
- Issues are triaged with milestones for next versions
- The *release manager* decides when the next release will be made, in accordance with the community needs
- He announces the estimated release date in advance ( at least 1 week)
- Issues are re-triaged and the date can be moved according to how the work progresses
- CHANGES.md is checked to be sure that it contains a description of changes for this version
- When ready (all due tickets closed), the *release manager* tags the project(s) to release (data model, qWAT project) with the new version
- The *release manager* announces the new version ( mailing lists, IRC, twitter…)

## Developing the data model

- process for data model modifications
  - model deltas
  - tests
- conventions for adding specific fields

## Developing a QGIS project

- How to modify default project or create a new one
- How to share these modifications

## Adding new features to qWAT

- see contributor's guide for discussion process & issue management
- creating a specific plugin
- contributing to QGIS core



