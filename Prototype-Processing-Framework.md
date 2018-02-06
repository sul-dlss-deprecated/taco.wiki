# TACO Prototype Processing Framework

## TACO Processing Framework (based on steps below)

### Kinesis routers:
* **object router kinesis app**
   * retrieve record
   * If Access = world, send message to **publish_public_xml** (send druid / internal ID)
* **file router kinesis app**
   * retrieve record
   * build messages for topics based on metadata (_retrieve from Dynamo?_)
   * If make_deriv = TRUE, send message to **jp2_create** (send uuid, s3_path)
   * If generate_tech = TRUE, send message to **generate_tech_md**

### Kinesis Processing Apps / Nodes:
* **publish_public_xml kinesis app**
   * receive message
   * look up dynamo record on druid
   * transform json to XML for subset of fields
   * publish XML to S3
* **jp2_create kinesis app**
   * retrieve record
   * go get file
   * create jp2
   * upload to S3
   * create record in dynamodb for derivative with relation to original
   * update record in dynamodb for original with relation to derivative
* **tech_md kinesis app**
   * retrieve record
   * go get file
   * generate technical metadata
   * update record in dynamodb
* **update_md kinesis app**
   * retrieve record
   * update record in dynamodb

_Nota bene: The higher level expected processing that guides this analysis is that we are Object-focused (i.e. a client would provide low-level calls to TACO API via processing the Object first, then the File or Collection)._

## TACO Processing Steps (to become Directed-Acyclic Graphs)

### POST /resource with payload = JSON-LD representation of a Collection (@type=URI/Collection):
1. Well formed JSON? (syntactic only)
2. Permissions check? (call to Permissions service, to be stubbed out)
3. Check ("validate") that required fields for processing present:
   1. validate  @context
   1. validate @type=collection URI
   1. label (string)
   1. access (string): [‘world’, ‘stanford’, ‘location-based’, ‘citation-only’, ‘dark’]
   1. preserve (boolean)
   1. Deduplication of resources: Validate sourceid is unique within TACO if provided
   1. Check structural metadata (can only contain Objects, if children provided & we decide to point in that direction).
4. Give the Collection resource a DRUID (call out to Identifier service).
5. Persist the provided collection metadata with that DRUID.
6. Return the DRUID to the Client / User who made the request.
7. Message to TACO Processing for asynchronous resource processing:
   1. Add any auto-generated descriptive metadata.
      1. Mapping from Symphony or ArchivesSpace to Collections descriptive metadata.
   1. Add any auto-generated rights metadata.
   1. Add any other generated metadata
   1. Version (apply version 1 as this is a new Collection create request).
   1. Generate provenance (call to Provenance service)
   1. Publish the resource if access permits.
      1. Release the collection’s metadata to PURL
      1. Transform metadata to Public XML (do above)?
   1. Preserve the resource.
   1. Persist the update Collection metadata with that DRUID.


### PATCH /resource with payload = JSON-LD representation of a Collection (@type=URI/Collection):
1. Well formed JSON? (syntactic only)
2. Permissions check? (call to Permissions service, to be stubbed out)
3. Check ("validate") that required fields for processing present:
   1. validate  @context
   1. validate @type=collection URI
   1. label (string)
   1. access (string): [‘world’, ‘stanford’, ‘location-based’, ‘citation-only’, ‘dark’]
   1. preserve (boolean)
   1. Deduplication of resources: Validate sourceid is unique within TACO if provided
4. Give the Collection resource a DRUID (call out to Identifier service).
4. Retrieve the existing Collection metadata from DynamoDB.
5. Merge that existing metadata with provided new metadata from DynamoDB.
5. Persist the updated collection metadata with that DRUID.
6. Return the DRUID to the Client / User who made the request.
7. Message to TACO Processing for asynchronous resource processing:
   1. Check structural metadata (can only contain Objects, if children provided).
   1. Add any auto-generated descriptive metadata.
      1. Mapping from Symphony or ArchivesSpace to Collections descriptive metadata.
   1. Add any auto-generated rights metadata.
   1. Add any other generated metadata
   1. Version
      1. Add version metadata (if indicated it is a new, user-defined version).
      1. If new version, kick off removal of previous version from TACO only except for “stub management” object of previous version.
   1. Generate provenance (call to Provenance service)
   1. Publish the resource if access permits.
      1. Release the collection’s metadata to PURL
      1. Transform metadata to Public XML (do above)?
   1. Preserve the resource.
   1. Persist the update Collection metadata with that DRUID.

### POST /resource with payload = JSON-LD representation of a Digital Repository Object (@type=URI/Object):
1. Well formed JSON? (syntactic only)
2. Permissions check? (call to Permissions service, to be stubbed out)
3. Check ("validate") that required fields for processing present:
   1. validate  @context
   1. validate @type=object URI
   1. label (string)
   1. access (string): [‘world’, ‘stanford’, ‘location-based’, ‘citation-only’, ‘dark’]
   1. publish (boolean)
   1. preserve (boolean)
   1. Deduplication of resources: Validate sourceid is unique within TACO if provided
4. Give the Object resource a DRUID (call out to Identifier service).
5. Persist the provided object metadata with that DRUID.
6. Return the DRUID to the Client / User who made the request.
7. Message to TACO Processing for asynchronous resource processing:
   1. Check structural metadata (can only contain other Objects or Files, if children provided).
   1. Add any auto-generated descriptive metadata.
      1. Mapping from Symphony or ArchivesSpace to Collections descriptive metadata.
   1. Add any auto-generated rights metadata.
   1. Add any other generated metadata
   1. Version (apply version 1 as this is a new Object create request).
   1. Generate provenance (call to Provenance service)
   1. Publish the resource if access permits.
      1. Release the Object's metadata to PURL
      2. Transform metadata to Public XML (do above)?
   1. Preserve the resource.
   1. Persist the updated Object metadata with that DRUID.


### PATCH /resource with payload = JSON-LD representation of a Digital Repository Object (@type=URI/Object):
1. Well formed JSON?
1. Permissions check?
1. Required fields for processing present?
   1. validate  @context
   1. validate @type=object URI
   1. label (string)
   1. access (string): [‘world’, ‘stanford’, ‘location-based’, ‘citation-only’, ‘dark’]
   1. publish (boolean)
   1. preserve (boolean)
   1. Deduplication of resources: Validate sourceid is unique within TACO if provided
1. Query dynamo for old object
1. Merge old with new (including overwrites)
1. Persist the merged object metadata as a new Dynamo resource
1. Provide info back to User
1. Send message to Processing: 
   1. Check structural metadata (can only contain Objects or Files, if children provided).
   1. Add any auto-generated descriptive metadata.
      1. Mapping from Symphony or ArchivesSpace to Collections descriptive metadata.
      1. Type-specific metadata processing and advanced validation.
      1. Regeneration question here
   1. Add any other generated metadata
      1. Provenance
      1. Version.
         1. Add version metadata if new user-defined version.
         1. Kick off removal of previous version from TACO only except for “stub management” object of previous version
   1. Publish, Update or Remove the updated resource if access permits / changes.
      1. Transform metadata to Public XML (do above)
      1. Release (or remove) the object’s metadata to PURL
   1. Preserve the updated resource.
   1. Persist the updated object with that DRUID.

### POST /resource with payload = JSON-LD representation of a File (@type=URI/File):
1. Well formed JSON?
1. Permissions check?
1. Required fields for processing present?
   1. validate  @context
   1. validate @type=File URI
   1. label (string)
   1. filename (string)
   1. filepath (string)
   1. access (string): [‘world’, ‘stanford’, ‘location-based’, ‘citation-only’, ‘dark’]
   1. download (boolean)
   1. publish (boolean)
   1. shelve (boolean)
   1. preserve (boolean)
   1. Deduplication of resources: Validate sourceid is unique within TACO if provided
1. Generate & assign UUID
1. Generate an identifier based off Object DRUID & filename
1. Persist the provided File resource with that DRUID.
1. Provide info back to User
1. Send message to Processing: 
   1. Check structural metadata (can not contained anything, points to a binary).
   1. Add any auto-generated technical metadata.
      1. JHove Technical Metadata Generation
      1. Exif generation of technical metadata
      1. Assert provided technical metadata.
   1. File-type specific binary processing and advanced validation.
   1. Add any auto-generated rights metadata.
   1. Add any other generated metadata
      1. Version (apply version 1).
      1. Provenance
   1. Publish the resource if access permits.
      1. Release the object’s metadata to PURL
      1. Transform metadata to Public XML (do above)?
      1. Shelve the resource if access permits.
      1. Release the object’s file to Stacks
   1. Preserve the File (within object context?).
   1. Persist the updated File resource with that DRUID.

### PATCH /resource with payload = JSON-LD representation of a File (@type=URI/File):
Being written up.

### POST /file with payload = file binary:
Being written up.

## Current Robots + Workflows Steps

Reviewed for first pass of mapping required processing steps to our TACO Processing Framework.

### Core

**Assembly (Items Only): assemblyWF ([robot suite](https://github.com/sul-dlss/assembly) | [workflow definition](https://sul-dor-prod.stanford.edu/fedora/objects/druid:rs056hz6024/datastreams/workflowDefinition/content) | [config.yaml](https://github.com/sul-dlss/assembly/blob/master/config/workflows/assemblyWF/process-config.yaml))**

1. Start-assembly (Initiate assembly of the object)
   1. Just starts assembly workflow
1. Content-metadata-create (method) (Create content-metadata from stub content metadata if it exists)
   1. Checks resource is an Item (Object)
   1. Raise an issue if both stub content metadata + full content metadata exists
   1. Checks if full content metadata exists (as to not overwrite it)
   1. If stub content metadata exists: iterate through list of Files and add assertions to Item for each file contained, order, filepath
   1. If no content metadata exists: queries the current filepath / directory for all files, iterates through that lists and adds files to Item metadata
1. Jp2-create (method) (Create JP2 derivatives for any images in object)
   1. For each supported image type that is part of specific resource types, generate a jp2 derivative and modify content metadata XML to reflect the new file.
   1. For an Item, grab all files matching a supported type
   1. Create a new Image object for the JP2
   1. Fail / stop job if a JP2 for the starting / original File already exists
   1. Create the JP2
   1. Rename the JP2 based off starting / original File’s name
   1. Associate with Image object and Item object
1. Checksum-compute (method) (Compute and compare checksums for any files referenced in contentMetadata)
   1. For each file in the Item (Object):
   1. Compute new checksum (mda5 and sha1)
   1. If File metadata contains a checksum, compare & raise error if fails
   1. Otherwise, assert checksum in File metadata
1. Exif-collect (method) (Calculate and add exif, mimetype, file size and other attributes to each file node in contentMetadata)
   1. For each file in the Item (Object):
   1. Add the following regardless of Item type:
      1. mimetype (unless already exists)
      1. filesize (unless already exists)
      1. Add preservation, release information based on mimetype unless that information provided
         1. NEEDS MORE INFO
         1. preserve?
         1. publish?
         1. Shelve?
   1. If image, adds image info (height + width) metadata
   1. Otherwise, just ensures type in metadata is ‘File’
1. Accessioning-initiate (method) (Initiate workspace and start common accessioning) 
   1. Creates druid-compliant workspace via dor-services
   1. Posts resource to that workspace via POST to dor-services
   1. kicks off accessioning / accessionWF via dor-workflow-services

**Accession: accessionWF (robot suite | workflow definition)**
1. start-accession (Start Accessioning)
   1. Just starts common accessioning / accession workflow
1. Descriptive-metadata (method) (default XML) (Descriptive Metadata)
   1. Check that newer descriptive metadata data stream doesn’t exist
   1. Builds a descriptive metadata datastream in Fedora based on a file in the local workspace 
1. Rights-metadata (method) (default XML) (Rights Metadata)
   1. Check that newer descriptive metadata data stream doesn’t exist
   1. Builds a rights metadata datastream in Fedora based on a file in the local workspace 
1. content-metadata (method) (default XML) (Content Metadata)
   1. Check that newer descriptive metadata data stream doesn’t exist
   1. Builds a content metadata datastream in Fedora based on a file in the local workspace 
1. technical-metadata (method) (Technical Metadata)
   1. Check that newer descriptive metadata data stream doesn’t exist
   1. Builds a technical metadata datastream in Fedora based on a file in the local workspace 
1. shelve (method) (Shelve content in Digital Stacks)
   1. Determine if Files have changed between the object save and what is in persistence
   1. Determine the location of the Files in persistence
   1. Determine the workspace location of the Files to be added / removed
   1. Either:
      1. Remove the file from Stacks
      1. Rename the file in Stacks
      1. Or Move the file into Stacks
1. publish (method) (Publish Metadata)
   1. Check rights > access > discover for world
   1. If so, copies copies public_xml over to Purl’s cache
   1. Otherwise, prunes from current document cache
1. provenance-metadata (method) (Provenance Metadata)
   1. Add repository, object DRUID, who / workflow process, event text to provenance streams
1. sdr-ingest-transfer (method) (Initiate Ingest into Preservation)
   1. Transfers an object to SDR Ingest Service. Appears to have once required an Agreement for this, but robot passes in “”.
1. sdr-ingest-received (method) (Signal from SDR that object has been received)
   1. ??
   1. Receive notice the ingest was received (where?)
1. reset-workspace (method) (Reset workspace by renaming the druid-tree to a versioned directory)
   1. Clean up workspace based on DRUID and version
1. End-accession (method) (Clean up any diff caches and set disseminationWF:cleanup to waiting)
   1. Search for a special additional dissemination workflow from the object’s APO
   1. Moves on to dissemination

**Dissemination: disseminationWF (robot suite [??] | workflow definition)**
1. Clean up work space?

### Other

**gisAssemblyWF**
* Start-gis-assembly-workflow
* Register-druid
* Author-metadata
* Approve-metadata
* extract-thumbnail
* extract-iso19139
* generate-geo-metadata
* generate-mods
* assign-placenames
* finish-metadata
* wrangle-data
* approve-data
* package-data
* normalize-data
* extract-boundingbox
* finish-data
* generate-content-metadata
* load-geo-metadata
* finish-gis-assembly-workflow
* start-assembly-workflow
* Start-delivery-workflow

**eemsAccessionWF**
* Register-object
* submit-tech-services
* eems-transfer
* submit-marc
* check-marc
* catalog-status
* other-metadata
* Start-accession

**hydrusAssemblyWF**
* start-deposit
* submit
* approve
* Start-assembly

**etdSubmitWF**
* register-object
* submit
* reader-approval
* registrar-approval
* submit-marc
* check-marc
* catalog-status
* other-metadata
* start-accession
* Binder-transfer

**wasSeedPreassemblyWF**
* start
* build-was-seed-druid-tree
* desc-metadata-generator
* thumbnail-generator
* content-metadata-generator
* End-was-seed-preassembly

**wasCrawlPreassemblyWF**
* start
* build-was-crawl-druid-tree
* metadata-extractor
* content-metadata-generator
* technical-metadata-generator
* desc-metadata-generator
* End-was-crawl-preassembly

**registrationWF**
* register
* Digitization

**digitizationWF**
* initiate
* digitize
* Start-accession

**dpgImageWF**
* initiate
* tracking_db
* scan
* completeness
* postprocessing
* imageqc
* import_files
* md5_gen
* copy_to_assembly
* md5_verify_assembly
* delete_scratch
* Digitized

**goobiWF**
* start
* goobi-notify

**versioningWF**
* start-version
* submit-version
* start-accession


**gisDeliveryWF**
* start-gis-delivery-workflow
* load-vector
* load-raster
* load-geoserver
* load-geowebcache
* seed-geowebcache
* finish-gis-delivery-workflow
* Start-gis-discovery-workflow


releaseWF
* start
* release-members
* release-publish
* update-marc


**wasCrawlDisseminationWF**
* start
* cdx-generator
* cdx-merge-sort-publish
* Path-indexer

**wasDisseminationWF**
* start
* Start-special-dissemination

**wasSeedDisseminationWF**
* start
* update-thumbnail-generator


**gisDiscoveryWF**
* start-gis-discovery-workflow
* generate-geoblacklight
* load-geoblacklight
* export-opengeometadata
* Finish-gis-discovery-workflow

**swIndexWF**
* indexed_to_localhost
* indexed_to_sw-solr-test

**preservationAuditWF**
* moab-valid
* Preservation-audit

**sdrAuditWF**
* Audit-verify

**sdrIngestWF**
* start-ingest
* register-sdr
* transfer-object
* validate-bag
* verify-agreement
* complete-deposit
* update-catalog
* create-replica
* Ingest-cleanup

**sdrMigrationWF**
* migration-complete
* migration-metadata
* migration-register
* migration-start
* migration-transfer


**googleScannedBookWF**
* register-object
* descriptive-metadata
* google-convert
* google-download
* process-content
* sdr-ingest-transfer
* sdr-ingest-deposit
* shelve
* cleanup
* sdr-ingest-archive

## Airflow Pattern(s)


## Confluent Pattern(s)
* Brokers: Kafka brokers that form the messaging, data persistency and storage tier of Apache Kafka
* Client APIs:
* Producer API: Java Client that allows an application to publish a stream records to one or more Kafka topics.
* Consumer API: Java Client that allows an application to subscribe to one or more topics and process the stream of records produced to them.
* Streams API: Allows an application to act as a stream processor, consuming an input stream from one or more topics and producing an output stream to one or more output topics, effectively transforming the input streams to output streams. It has a very low barrier to entry, easy operationalization, and a high-level DSL for writing stream processing applications. As such it is the most convenient yet scalable option to process and analyze data that is backed by Kafka.
* Connect API: A component to stream data between Kafka and other data systems in a scalable and reliable way. It makes it simple to configure connectors to move data into and out of Kafka. Kafka Connect can ingest entire databases or collect metrics from all your application servers into Kafka topics, making the data available for stream processing. Connectors can also deliver data from Kafka topics into secondary indexes like Elasticsearch or into batch systems such as Hadoop for offline analysis.

