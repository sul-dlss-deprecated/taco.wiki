# Questions Answered by this Documentation

Taken from the original work in the [Prototype Processing Framework](https://github.com/sul-dlss-labs/taco/wiki/Prototype-Processing-Framework#taco-processing-steps-to-become-directed-acyclic-graphs).

WORK IN PROGRESS NOT VALID NOT IMPLEMENTED JUST IDEAS IN A SPACE MULTIPLE PEOPLE CAN EDIT

1. Clarify what processing steps happen when + where within TACO Code
    1. What data serialization is required for each step: Recommendation is to use `map[string]interface{}`.
    2. What other code (using the packages framing) is recommended for each step.
    3. What other data specs are required for each step
    4. Start with our Handlers for this
2. Clarify what data serialization gets passed through TACO Code
3. Can we separate out Swagger (+ generated code), MAPs, Example updates to make PRs / shifts smaller

—————————————————

# Deposit Resource
- **Input:** `operations.DepositResourceParams` (struct) > `Params`
- **Request handling:** save `Params` data to variables:
    - Save `Params.Payload` (`map[string]interface{}`) to `Resource` variable
    - Save `params.HTTPRequest.Header.["On-Behalf-Of"]` (string) to `Agent` variable
    - Save `resource["@type"]` value (URI string) to `Resourcetype` (string, controlled value) variable
    - If any of the above are empty or an unrecognized value (for `Resourcetype`), return data error to Client.
- **Permissions check:**
    - Pass `Agent`, `Resourcetype`, `Deposit` to Permissions Service via HTTP call
        - If response from Permissions Service is `True`, proceed
        - If response from Permissions Service is `False`, return a permissions error response to User (“You are not allowed etc.”)
- **Validation Checks:** Based on `Resourcetype` value, map the `Resource` to the appropriate deposit validation call
  - Input: `Resource` (`map[string]interface{}`) & `Resourcetype` (string)
  - Encode / Marshal `Resource` (`map[string]interface{}`) to a JSON String
  - Run JSON Schema Validation on the Resource JSON string against its `maps/DepositType.json` (knows which to validate against due to `Resourcetype`)
    - If invalid, return data error to API caller (e.g. “Missing %v”, field)
    - If valid, proceed (below)
  - Run any other type-dependent validation checks
    - If `Resourcetype` is `Collection` or `Object`:
      - Check `Resource` (`map[string]interface{}`) for `Identification.SourceId` (`string: map` > `string: string`, will require casting)
        - If `Resource.Identification.SourceId` exists, retrieve & save to `sourceId` (string):
          - Call to Dynamo’s SourceId Secondary Index to check that `sourceId` value does not already exist
            - If it already exists, return error to API caller (i.e. “Item is not unique; source ID already exists.”)
            - If it does not, proceed
        - If `Identification.SourceId` is not in Resource, proceed
    - If `Resourcetype` == `Collection`:
      - Check if `Resource` for a `Collection` has `Structural.HasMember` (array of string, druid + version)
        - If so, check that all members are either type `Collection` or type `Object`
        - If not, proceed
    - If `Resourcetype` == `Object`:
      - Check if `Resource` for a `Object` has `Structural.HasMember` (array of string, druid + version)
        - If so, check that all members have `@type` == `Object URI`
        - If not, proceed
      - Check if `Resource` for a `Object` has `Structural.Contains` (array of string, UUID + version)
        - If so, check that all contained resources have `@type` == `Fileset URI`
        - If not, proceed
    - If `Resourcetype` == `Fileset`:
      - Check if `Resource` for a `Fileset` has `Structural.ContainedBy` (array of string, druid + version)
        - If so, check that all parents (`ContainedBys`) ave `@type` == `Object URI`
        - If not, return structural data error (e.g. "You are creating a Fileset without a representative Object")
    - If `Resourcetype` == `File`:
      - Check if `Resource` for a File has `Structural.ContainedBy` (array of string, UUID + version)
        - If so, check that all parents (`ContainedBys`) have `@type` == `Fileset URI`
        - If not, return structural data error (e.g. "You are creating a File without a container Fileset")
- **Identifiers Minting:** Request a new ID(s) for `Resource` based on `Resourcetype`
  - If `ResourceType` == `Collection` or `Object`, request a DRUID (SDR Identifier)
    - If DRUID minted, assert the DRUID to `Resource` at `Identification.Identifier` (map, string) (requires casting)
    - If DRUID cannot be minted, error out / return a process cannot be completed at this time error to client.
  - If `ResourceType` == `Fileset` or `File`, generate a UUID (SDR Identifier)
    - If UUID generated, assert the UUID to `Resource` at `Identification.Identifier` (map, string) (requires casting)
    - If UUID cannot be generated, error out / return a process cannot be completed at this time error to client.
  - For all `resourceType` values, generate a secondary UUID (TACO Internal Identifier)
     - If UUID can be minted, asserted the UUID to `Resource` at `Id` (string)
     - If UUID cannot be generated, error out / return a process cannot be completed at this time error to client.
- **System Data Munging:**
  - Add Version information
    - On `Resource`, assert `version` (top level field) == `1` (integer).
    - On `Resource`, assert `currentVersion` (top level) == `True` (boolean).
  - Add System Metadata
    - On `Resource`, assert `depositor` (top level field, `Agent` object) using `Agent` value (open policy question here).
- **Persist Resource Metadata:**
  - Write `Resource` (`map[string]interface{}`) to DynamoDB.
- **Notify Processing Stream:**
  - Send Message to Kinesis Router Stream with TACO Internal Identifier (`Resource.Id` [string, UUID]), `Resourcetype`, & Action == `Deposit` (this may and probably will continue to evolve).
- Return to client the SDR Identifier (`Resource.identification.identifier` [string, DRUID]).

# Deposit File
- **Input:** `operations.DepositFileParams` (struct) > `Params`
- **Request handling:** save `Params` data to variables:
    - Save `Params.Upload` (`runtime.File`) to `Binary` variable
    - Save `Params.Filename` (`runtime.Filename`) to `Filename` variable
    - Save `Params.FilesetID` (string) to `FilesetID` variable
    - Save `Params.MIMEType` value (string, MIME Type) to `FileMIMEType` variable
    - Save (always) `File` value (string) to `ResourceType` variable
    - Save `params.HTTPRequest.Header.["On-Behalf-Of"]` (string) to `Agent` variable
    - If any of the above are empty or an unrecognized value, return data error to Client.
- **Permissions check:**
    - Pass `Agent`, `Resourcetype`, `Deposit`, `Context` (`FilesetID`) to Permissions Service via HTTP call
        - If response from Permissions Service is `True`, proceed
        - If response from Permissions Service is `False`, return a permissions error response to User (“You are not allowed etc.”)        
- **Build Minimal File (metadata) Resource:**
  - Create a `Resource` (`map[string]interface{}`) instance
  - On `Resource`:
    - Assert `Filename` on `Resource` as `label`
    - Assert `MIMEType` on `Resource` as `hasMimeType`
    - Assert `Resourcetype` on `Resource` as `@type` (need to generate File type URI)
    - Assert `FilesetID` on `Resource` as `structural.isContainedBy` (map, string)
    - Assert File processing defaults:
      - `Access.Access` set to `Dark`
      - `Access.Download` set to `Dark`
      - `Admin.Preserve` set to `False`
- **Identifiers Minting:** Request a new ID(s) for `Resource` based on `Resourcetype`
  - Generate a UUID (SDR Identifier) & Assert UUID on `Resource` at `Identification.Identifier` (map, string)
    - If UUID cannot be generated, error out / return a process cannot be completed at this time error to client.
  - Generate a secondary UUID (TACO Internal Identifier) & Assert the UUID to `Resource` at `Id` (string)
     - If UUID cannot be generated, error out / return a process cannot be completed at this time error to client.
- **Persist File Binary:**
  - Save `Binary` to the persistence file store
  - Assert the returned filestore address on `Resource` as `file-location`
- **System Data Munging:**
  - Add Version information
    - On `Resource`, assert `version` (top level field) == `1` (integer).
    - On `Resource`, assert `currentVersion` (top level) == `True` (boolean).
  - Add System Metadata
    - On `Resource`, assert `depositor` (top level field, `Agent` object) using `Agent` value (open policy question here).
- **Persist File Resource Metadata:**
  - Write `Resource` (`map[string]interface{}`) to DynamoDB.
- **Notify Processing Stream:**
  - Send Message to Kinesis Router Stream with TACO Internal Identifier (`Resource.Id` [string, UUID]), `File`, & Action == `Deposit` (this may and probably will continue to evolve).
- Return to client the SDR Identifier (`Resource.identification.identifier` [string, UUID]).

# Update Resource

# Update File

# Retrieve Resource

- **Input:** `operations.RetrieveResourceParams` (struct) > `Params`
- **Request handling:** save `Params` data to variables:
  - `params.ID` to variable `requestedID` (string): provided resource identifier to retrieve.
  - `params.Version` to variable `requestedVersion` (integer | null): provided version of resource to retrieve.
  - `params.HTTPRequest.Header.["On-Behalf-Of"]` (string) to `Agent` variable.
- **Query Resource (ID, Version) from Metadata Persistence Layer:**
  - If `Version` exists / was provided:
    - Query DynamoDB `resources` table for `id` == `ID`, `version` == `Version`
    - Save response `map[string]*dynamoAttribute` to `GenericResource` map (i.e. `map[string]interface{}`)
    - if no records are returned from Dynamo:
      - return a Resource Not Found error to client
    - if a record is found from Dynamo:
      - Save response `map[string]*dynamoAttribute` to `GenericResource` map (i.e. `map[string]interface{}`)
      - Return `GenericResource` to Resource
  - If `Version` is null / was not provided:
    - Query DynamoDB `resources` table for `id` == `ID` && `currentVersion` == `true`
    - if no records are returned from Dynamo:
      - return a Resource Not Found error to client
    - if a record is found from Dynamo:
      - Save response `map[string]*dynamoAttribute` to `GenericResource` map (i.e. `map[string]interface{}`)
      - Return `GenericResource` to `Resource`
- **Permissions check:**
    - Pass `Agent`, `Resourcetype`, `Retrieve`, `requestedID` to Permissions Service via HTTP call
        - If response from Permissions Service is `True`, proceed
        - If response from Permissions Service is `False`, return a permissions error response to User (“You are not allowed etc.”)
- Save `Resource` (`map[string]interface{}`) as instance of `models.GenericResource`
- Return to client `Resource` as payload through `operations.NewRetrieveResourceOK().WithPayload(response)`

# Delete Resource
