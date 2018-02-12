Generated from the Design work done by the Phase 1 Team here: https://docs.google.com/document/d/1er1VfoDT2opdfk3CU0NnJdi87lXzqM-qkKwYYH8QPJE/edit#heading=h.2rdnfcyw58k4

# SDR3 Data Model Overview

![SDR3 Data Model Diagram](https://docs.google.com/drawings/d/e/2PACX-1vRMIMJZZYT0U_ntGms36kA020v7r5H3bGfMUUbQY24H7k3jkFOLzi1QnJAmCKiO97b67jN40hubD7CI/pub?w=1440&h=1080)

# SDR3 Metadata Application Profiles

Broken out according to resource type (Collection, Object, Fileset, File).

## Digital Repository Object (DROs, aka Object)
*Definition:*  Domain-defined abstraction of a “work”. Digital Repository Objects’ abstraction is describable for our domain’s purposes, i.e. for management needs within our system. Maps to PCDM:Object. [More information on SDR3 Digital Repository Objects](https://docs.google.com/document/d/1lGmz-Qllyp1nS4vt-rG612efRT7ji1iUL80Xygju3Us/edit#heading=h.2yto5q3u9di8).

*Structural Expectations*:
- Can contain zero or more FileSets(s). 
- Can have zero or more component (member) Digital Repository Objects. 
- Can not contain Files or Collections.

*Scope of the abstraction for an DRO within our domain:*
- Delineates a discoverable entity; 
- Delineates a unit of ownership; 
- Delineates a unit of preservation;
- Delineates (along with Digital Repository Collections) a unit of what our domain versions.

*Object Subclasses / Content Types*:
- 3d
- Agreement
- Book
- Document
- Geo
- Image
- Page
- Photograph
- Manuscript
- Map
- Media
- Track
- Web archive binary
- Web archive seed

*Profile*:

### Expectation key

Code | Description
---- | -----------
M    | Mandatory
M+   | Mandatory if applicable
R    | Recommended
R+   | Recommended if applicable

### Source key

Code | Description
---- | -----------
U    | User supplied only
U+   | User supplied if provided, System derived otherwise
S    | System derived only

See the JSONschema specified MAP here:

TBD: RDF specified MAP for `@context` node.

Field | Expectation | Cardinality | Source | Value Type | Definition | Notes
----- | ----------- | ----------- | ------ | ---------- | ---------- | -----
*contains* | M+ | 0...n | U | File Grouping | Groupings of files that are the digital representation of the DRO | n/a
has member | M+ | 0...n | U | DRO | Component or “children” digital repository objects that are a part or portion of this “parent” or aggregate DRO. | n/a
order(s) of members | M+ | 0...n | U+ | ??? | A provided sequence or ordering of members of the DRO, including some metadata about the sequence (i.e. order label, order type, if order is primary, etc.) | Mandatory if applicable for display purposes at the very least. Need to indicate primary ordering if multiple sequences exist.
is member of | R+ | 0...n | U | DRO or DRC (Collection) | “Parent” or aggregate DRO or the Digital Repository Collection that this DRO belongs to. | n/a
content type (@type) | R | 1...n | U | DRO Subclass | The content type of the DRO. Selected from an established set of values. | Guides further MAP specifications and expectations.
is representation of | M+ | 0...n | U+ | External Object (via identifier) | A source resource or object (perhaps but not necessarily analog or physical) that the DRO is a digital representation of. | Also known as source. Used previously for deduping, need to revisit that requirement for auto-generated source IDs.
