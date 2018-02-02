# Welcome to the DLSS TACO Prototype wiki!

## About SDR3 & TACO

The **SDR3 Management API and Persistence Skeleton, aka TACO**, is foundational and extensible work for the evolution of our current digital object repository. It is the basis for new & existing components, addressing core problematic technology (namely, Fedora 3) while serving user requirements for flexible and consistent ingest and data models. 

The DLSS TACO Prototype is a core part of our SDR3 Evolution plan. You can read more about the SDR3 Evolution plan on it's [DLSS Consul Page](https://consul.stanford.edu/pages/viewpage.action?pageId=157484678). We would particularly point you to our [SDR3 Evolution Roadmap](https://docs.google.com/document/d/1Cck8M9GGVHJ-F7_5X3O-k0U3WH6LMN-ZQg41hBmblYs/edit) for understanding the context on this TACO Prototype work.

## About TACO Prototype Work Cycle

### TACO Prototype Goals (decided & approved by SDR3 Design Committee)

The TACO Prototype work cycle is our first SDR3 work cycle. We have a few goals for this TACO Prototype work:

Functional Goals | Technological Goals | Process Goals
--- | --- | ---
Deposit resources (binaries & metadata) into the repository core via RESTful API. | Drive forward DLSS repository API specifications, implementations, & practices. | Work towards new core with something visible to limited stakeholders to make it real-er.
Retrieve deposited resources from the repository core via RESTful API. | Test & select implementation options for our current design. | Get feedback on design, check for roadblocks.
Persist resources in canonical datastores. | Vet our data models & metadata profiles. | Keep to high-level, extensible functional blocks.
Perform skeletal resource processing for repository needs (i.e. workflows). | Test feasibility of possible technologies: Hyrax integration points; Test throughput / scalability; SDR2 & SDR3 analytics; Inform serverless / cloud practices. | Showcase internal / lower stack rewrites needed for moving middle and end-user codebases forward.

### TACO Prototype Technology Evaluation & Selection

_See detailed information on prototype technology evaluation & selection here; and the derived slidedeck on our prototype technology evaluation & selections here._

We are documenting where we've started evaluation of both the TACO Design (coming from SDR3 Design Group) and feasibility of new technologies for the requirements outlined in this prototype:

- [Language and Framework for TACO Prototype Only](/sul-dlss-labs/taco/wiki/Prototype-Language-&-Framework-Selection)
- [Persistence Layer](/sul-dlss-labs/taco/wiki/Prototype-Persistence-Layer-Selection)
- [Processing Framework](/sul-dlss-labs/taco/wiki/Prototype-Processing-Framework)
- [Cloud-first but Cloud-neutral Work](/sul-dlss-labs/taco/wiki/Prototype-Cloud-Work)
- [API, System, & Codebase Designs](/sul-dlss-labs/taco/wiki/Prototype-API-Design)

## Other Workcycle Documentation

[TACO Design Documents, Meeting Notes, etc. can be found in our TACO Prototype Google Drive folder.](http://bit.ly/TACOgdrive)

## SDR3 Design Documentation

The TACO Workcycle is driven by the design decisions made during the [SDR3 design cycle](http://bit.ly/SDR3gdrive).