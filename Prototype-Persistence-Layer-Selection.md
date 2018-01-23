# TACO Prototype Persistence Layer / Store

This outlines and presents the criteria and rational that was used by the TACO Prototype development team for initial persistence layer selection for both metadata and files.

## Metadata Persistence Criteria
* Performant
* JSON Document support
* Versioning?
* ACID & Transactionality?
* Dept. Usability
* Cloud Support (RDS, Dynamo,…_
* Distributed (reads?)
* Schema & Indexing
* Queries
* Costs
* Not Linked Data / LDP
* Support?
* Docs?
* Libraries?

## Options
* Postgres
* RDS
* Redis
* Dynamo
* CouchDB

***

## Files Persistence Criteria
* Handle large files
* Easy to manage
* Relationships between files?
..* Prefer IDs in metadata
* Content Addressable?
* Affordability / Cost

## Options
* S3 
* NFS Mount
* Shared Partition
* IPFS

Note: Start with S3 to allow for cost analysis and ability to use something else later if necessary.
