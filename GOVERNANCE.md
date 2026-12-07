# Governance

## Status

GEMS is developed today by the Antares Simulator team at RTE.
The project has no Technical Charter and no Technical Steering Committee (TSC) yet.

This document describes the governance proposed for the project.
It follows the [repository recommendations](https://tac.lfenergy.org/best_practices/repo.html) and the [TSC FAQ](https://tac.lfenergy.org/process/tsc_faq.html) of the LF Energy Technical Advisory Council (TAC).
Items that are not decided yet are marked `TO BE CONFIRMED BY THE MAINTAINERS`.

Participation in the project is open to anyone and is not bound to corporate affiliation.

## Technical Charter

Technical Charter: TO BE CONFIRMED BY THE MAINTAINERS.

The charter is not copied in this repository.
This section will link to it once it is approved.
If this document and the charter disagree, the charter prevails.

## Project roles

### Contributor

A contributor is anyone who proposes a change to the project: documentation, model libraries, examples.

How to become a contributor:

* Read the [contribution guide](doc/support/contributing.md) and the [development guidelines](doc/support/dev-guidelines.md).
* Open a pull request.
* Have the pull request approved by a committer and merged.

There is no formal exit from this role.

### Committer

A committer has write access to the repository.
Write access is tied to this role: nobody gets write access without being a committer.

Responsibilities:

* Triage issues and review pull requests from other committers and from the community.
* Keep open pull requests moving, or close them.
* Follow the project communication channels.
* Take part in project decisions and votes.

How to become a committer:

* Show knowledge of the project through contributions and reviews.
* Open a pull request that adds your GitHub login to the list of committers.
* A majority of the current committers approves the pull request. The pull request is the record of the vote.
* Once the pull request is merged, a repository administrator grants write access.

How a committer leaves the role:

* A committer who no longer wants or is no longer able to carry out these responsibilities steps down by opening a pull request that moves their login to the list of former committers. The [LF Energy governance template](https://github.com/lf-energy/tsc-template/blob/main/GOVERNANCE.md) calls this status "emeritus".
* In other cases, the committers can remove a committer by the vote described below.
* In both cases the pull request is the record, and a repository administrator removes write access once it is merged.

### Lead

The committers elect a lead, and optionally a co-lead, by the vote described below.

The lead:

* is the primary point of contact for the project;
* chairs the TSC meetings and sets their agenda with the other committers;
* represents the project to the LF Energy TAC;
* coordinates the project with other projects and committees.

The lead leaves the role by stepping down or by a vote of the committers.
The committers then elect a new lead.
Term length: TO BE CONFIRMED BY THE MAINTAINERS.

## Current leaders

* Lead: TO BE CONFIRMED BY THE MAINTAINERS
* Committers: TO BE CONFIRMED BY THE MAINTAINERS
* Former committers: none

## Decisions and voting

Technical decisions and committer membership are first worked out by consensus between the people involved, in the open, on issues and pull requests.

If no consensus is reached, the committers decide.
If the committers cannot agree, the question is put to a vote:

* Each committer has one vote.
* A decision passes with a simple majority of the committers.
* The vote takes place in a GitHub issue or pull request, or in a TSC meeting. In that case the result is written in the meeting notes.

Adding or removing a committer always requires a vote, recorded in a pull request.

Quorum: TO BE CONFIRMED BY THE MAINTAINERS. It is defined in the Technical Charter.

## TSC meetings

The TSC is made of the committers.
TSC meetings are open to anyone, unless a sensitive issue requires a private meeting.

* Schedule and joining instructions: TO BE CONFIRMED BY THE MAINTAINERS
* Agendas and meeting notes: TO BE CONFIRMED BY THE MAINTAINERS

## Other policies

* Branching, versioning, CI and release workflow: [development guidelines](doc/support/dev-guidelines.md).
* Roadmap: [roadmap](doc/home/roadmap.md).
* Support and contact: [support and contact](doc/support/contact.md).

## Changes to this document

Changes to this document are proposed by pull request and approved by a majority of the committers.
