# Legacy Refritos: Event-Driven Processing Framework

## This is a legacy page. We decided to not go this route after getting further along in the prototype. It is kept here for reference and memory sake of routes tried in SDR3 prototype work.


***


## TACO to Refritos Data Records (Event Messages)

TACO sends an event message (or data record) to our primary kinesis router stream, consisting of `TACO Identifier`, `Action`, `Resource Type`.

* `TACO Identifier` is the UUID string stored at `Resource.Id` (or in some processing steps, `NewResource.Id`, `ExistingResource.Id`)
* `Resource Type` is the Type string derived from `Resource.@type` (i.e. `Collection`, `DRO`, `Fileset`, `File`)
* `Action` is the Processing Request Action string selected from `Deposit`, `Update`, `NewVersion`, `OldVersion`, `Delete`.

Timestamp of date sent / received should be assigned by each stream. Logging also should occur of each stream / event record.

Other data will be added to the event messages as the Status Endpoint and Provenance Service are built out.

## [Error Recovery Framework](#error-recovery-framework)

In the possible situation where a record is created in TACO but the messaging endpoint is unavailable:

1. Leave record in dynamodb with provided data as is
1. Log error of connection to kinesis
1. Error handling framework
  1. Retries sending unprocessed records to processing
  1. Ensure provenance / resource state is clear to know that the resource as received but not processed (a simple life-cycle state in MAP)

## Router / Filter Stream (Kinesis Analytics?)

*This may be removed at a later stage.*

Based on the `Resource Type` & `Action` in the received :
- take the event message,
- pull any other needed data (from DynamoDb or S3),
- assert / inject that additional data into the event message,
- send to the next appropriate stream.

`Resource Type`: `Collection`
`Resource Type`: `DRO`
`Resource Type`: `Fileset`
`Resource Type`: `File`

`Action`: `Deposit`
`Action`: `Update`
`Action`: `NewVersion`
`Action`: `OldVersion`
`Action`: `Delete`

## `Resource Type`: `Collection` && `Action`: `Deposit`

1. Add any auto-generated descriptive metadata.
  1. If `CatIds.CatId` == `bib{1234567}`, `CatIds.CatSource` == `Symphony`, `CatIds.Schema` == `MARC/XML` & `CatIds.Derive` == `True`, retrieve MARC/XML from Symphony, transform to SDR3 MAP, and overlay that metadata on the record in DynamoDB.
2. Multiple Paths:
  1. Publish the resource if `Access.Access` == `True`.
     1. Transform metadata to Public XML (i.e. PURL/XML form).
     1. Store that PURL/XML in Derivative S3 (PURL?).
     1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
     1. Message Access (via Purl-Fetcher) of new record.
  1. Preserve the resource if `Administrative.preserve` == `True`.
     1. Transform metadata to MOAB.
     1. Persist MOAB to S3 / Preservation pick-up spot.
     1. Notify Preservation.

## `Resource Type`: `DRO` && `Action`: `Deposit`

1. Add any auto-generated descriptive metadata.
 1. If `CatIds.CatId` == `bib{1234567}`, `CatIds.CatSource` == `Symphony`, `CatIds.Schema` == `MARC/XML` & `CatIds.Derive` == `True`, retrieve MARC/XML from Symphony, transform to SDR3 MAP, and overlay that metadata on the record in DynamoDB.
2. Multiple Paths:
  1. Publish the resource if `Access.Access` == `True`.
    1. Transform metadata to Public XML (i.e. PURL/XML form).
    1. Store that PURL/XML in Derivative S3 (PURL?).
    1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
    1. Message Access (via Purl-Fetcher) of new record.
  1. Preserve the resource if `Administrative.preserve` == `True`.
    1. Transform metadata to MOAB.
    1. Persist MOAB to S3 / Preservation pick-up spot.
    1. Kick off job to merge any contained Filesets or Objects into generated MOAB.

## `Resource Type`: `Fileset` && `Action`: `Deposit`

2. Multiple Paths:
  1. Publish the resource if `Access.Access` == `True`.
    1. Transform metadata to Public XML (i.e. PURL/XML form).
    1. Store that PURL/XML in Derivative S3 (PURL?).
    1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
    1. Merge into parent Object's PURL/XML (if exists).
    1. Message Access (via Purl-Fetcher) of new record.
  1. Preserve the resource if `Administrative.preserve` == `True`.
    1. Transform metadata to MOAB.
    1. Merge into parent Object's MOAB (if exists).
    1. Persist MOAB to S3 / Preservation pick-up spot.

## `Resource Type`: `File` && `Action`: `Deposit`

1. Add any auto-generated technical metadata.
   1. JHove Technical Metadata Generation
   1. Exif generation of technical metadata
   1. Assert provided technical metadata.
1. File-type specific binary processing and advanced validation. (TBD)
2. Multiple Paths:
  1. Publish the resource if `Access.Access` == `True`.
    1. If access permits, shelve the resource / release the object’s file to Stacks.
    1. Transform File metadata to Public XML (i.e. PURL/XML form).
    1. Store that PURL/XML in Derivative S3 (PURL?).
    1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
    1. Merge into parent Fileset's PURL/XML (if exists).
    1. Message Access (via Purl-Fetcher) of new record.
  1. Preserve the resource if `Administrative.preserve` == `True`.
    1. Transform metadata to MOAB.
    1. Merge into parent Fileset's MOAB (if exists).
    1. Persist MOAB to S3 / Preservation pick-up spot.


## `Resource Type`: `Collection` && `Action`: `Update`

1. Add any auto-generated descriptive metadata.
  1. If `CatIds.CatId` == `bib{1234567}`, `CatIds.CatSource` == `Symphony`, `CatIds.Schema` == `MARC/XML` & `CatIds.Derive` == `True`, retrieve MARC/XML from Symphony, transform to SDR3 MAP, and overlay that metadata on the record in DynamoDB.
1. Publish the resource if `Access.Access` == `True`.
   1. Transform metadata to Public XML (i.e. PURL/XML form).
   1. Over the existing PURL/XML in Derivative S3 (PURL?).
   1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
   1. Message Access (via Purl-Fetcher) of new record.

## `Resource Type`: `Object` && `Action`: `Update`

1. Add any auto-generated descriptive metadata.
 1. If `CatIds.CatId` == `bib{1234567}`, `CatIds.CatSource` == `Symphony`, `CatIds.Schema` == `MARC/XML` & `CatIds.Derive` == `True`, retrieve MARC/XML from Symphony, transform to SDR3 MAP, and overlay that metadata on the record in DynamoDB.
1. Publish the resource if `Access.Access` == `True`.
  1. Transform metadata to Public XML (i.e. PURL/XML form).
  1. Over the existing PURL/XML in Derivative S3 (PURL?).
  1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
  1. Message Access (via Purl-Fetcher) of new record.

## `Resource Type`: `Fileset` && `Action`: `Update`

1. Add any auto-generated descriptive metadata.
  1. If `CatIds.CatId` == `bib{1234567}`, `CatIds.CatSource` == `Symphony`, `CatIds.Schema` == `MARC/XML` & `CatIds.Derive` == `True`, retrieve MARC/XML from Symphony, transform to SDR3 MAP, and overlay that metadata on the record in DynamoDB.
1. Publish the resource if `Access.Access` == `True`.
   1. Transform metadata to Public XML (i.e. PURL/XML form).
   1. Over the existing PURL/XML in Derivative S3 (PURL?).
   1. Assert / inject field in DynamoDB record `Administrative.isDescribedBy` == S3 URI (or other filesystem pointer).
   1. Message Access (via Purl-Fetcher) of new record.



—————————————————

## Kinesis Scratch Space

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


—————————————————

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
