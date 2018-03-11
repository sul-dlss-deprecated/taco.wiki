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
- Input: `operations.DepositResourceParams` (struct) > `Params`
- Request handling: save `Params` data to variables: 
    - Save `Params.Payload` (`map[string]interface{}`) to `resource` variable
    - Save `params.HTTPRequest.Header.["On-Behalf-Of"]` (string) to `agent` variable
    - Save `resource.@type` value (URI string) to `resourcetype` variable
    - If any of the above are empty or an unrecognized value (for `resourcetype`), return data Error to Client.
- Permissions check:
    - Pass `agent`, `resourcetype` to Permissions Service via HTTP call
        - If response from Permissions Service is `True`, proceed
        - If response from Permissions Service is `False`, return an error response to User (“You are not allowed etc.”)
- VALIDATION
- Based on `resourcetype` value, map the `Resource` to a deposit validation call
    - Input: `Resource` (`map[string]interface{}`) & `Type` (could be passed or known according to code structure)
    - Encode / Marshal `Resource` (`map[string]interface{}`) to a JSON String
    - Run JSON Schema Validation on the Resource JSON string against its `maps/DepositType.json` (knows which to validate against due to knowledge of the Type)
        - If invalid, handle error response to API caller (i.e. “Missing %v”, field or the like)
        - If valid, proceed (below)
    - Run any other type-dependent validation checks
        - If `Type` is `Collection` or `Object`, Check `Resource` (`map[string]interface{}`) for `Identification.SourceId` (`string: map` > `string: string`)
            - If `sourceId` exists, retrieve `sourceId` (`string`, `Payload[“Identification”][“sourceId”]`)
                - Call to Dynamo’s SourceId Secondary Index to check that `sourceId` value does not already exist
                    - If it already exists, return error to API caller (i.e. “Item is not unique; source ID already exists.”)
                    - If it does not, proceed (below)
            - If `Identification.SourceId` is not in Resource, proceed(below)
        - Check if `Params.Payload` for a `Collection` has `Structural.HasMember` (array of string, druid + version)
            - If so, check that all members are either a Collection or an Object (how many calls to check this?)
        - Check if `Params.Payload` for a `Object` has `Structural.HasMember` (array of string, druid + version)
            - If so, check that all members are an Object
        - Check if `Params.Payload` for a `Object` has `Structural.Contains` (array of string, UUID + version)
            - If so, check that all contained resources are a Fileset
        - Check if `Params.Payload` for a `Fileset` has `Structural.ContainedBy` (array of string, druid + version)
            - If so, check that all parents (`ContainedBys`) are an Object
        - Check if `Params.Payload` for a File has `Structural.ContainedBy` (array of string, UUID + version)
            - If so, check that all parents (`ContainedBys`) are an Fileset
- IDENTIFIER // DATA MUNGING
    - Request a new ID for the Params.Payload (resource) based on Type
        - If Type == Collection or Object, request a DRUID
            - If a DRUID cannot be minted at that time, error out / return a process cannot be completed at this time error
            - If a DRUID can be minted, asserted the DRUID to Params.Payload at Identification.Identifier
        - If Type == Fileset or File, generate a UUID
            - If a UUID cannot be generated at that time, error out / return a process cannot be completed at this time error
            - If a UUID can be generated, asserted the UUID to Params.Payload at Identification.Identifier
        - For all Types of resources, generate a (possibly secondary) UUID
            - If a UUID cannot be minted at that time, error out / return a process cannot be completed at this time error
            - If a UUID can be minted, asserted the UUID to Params.Payload at Id (top level)
- DATA MUNGING
    - Add Version information for all types to the Params.Payload (resource)
        - Assert Version == 1 (integer) on `Resource` at `version` (top level)
        - Assert Current Version == True (boolean) on `Resource` at `currentVersion` (top level)
    - Add System Metadata
        - Add a `Depositor` field using the `Agent` value 
            - (Do we derive this from the Agent on the HTTP request headers? Or expect this is User provided in the metadata payload?)
- Write the `Resource` (`map[string]interface{}`) to DynamoDB
- Send a Message to Kinesis Stream with internal `UUID` for `Resource` (top level id), `Type`, and “Deposit” as the action (this may change but we send a message, basically)
- Return to client the DRUID or UUID (the `identification.identifier`).

# Deposit File

# Update Resource

# Update File

# Retrieve Resource

# Delete Resource
