# TACO Benchmarking Goals
* Comparison with Fedora4
  * Particularly data indest/update/retrieval performance
  * Multiple children object retrieval
  * bulk/batch ingest:
    * ingest through data model = "work" (object, fileset, file)
    * ingest multiple "full objects" (i.e. multiple works)
* Comparison with Fedora3 or DOR
  * DOR-services?
* HTTP at core of repository
* Code efficiency? (learning go patterns)

# TACO Benchmarking Scenarios

## Ingest metadata with (x) files
### Load 10,000 "works" and get times until "complete"
* Linear test
* Parallelized test (10,000 x 5-20 concurrent jobs)
  * Elastic scaling? (start with 1 container)
  * Get details of infrastructure
  * Propose infrastructure scaling functionality

## Update (non-version change), metadata only (10,000)
* Change 25-75% of metadata
* Works (i.e. file and fileset changes)
## Update (version change), metadata only (10,000)
* Change 25-75% of metadata
* Works (i.e. file and fileset changes)

## Retrieval
* Retrieve same "work"
* Retrieve unique "works"
* Retrieve objects (DRO, fileset, file) 
