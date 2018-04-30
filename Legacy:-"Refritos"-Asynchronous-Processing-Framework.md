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