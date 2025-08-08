

# Slot: agent 


_The person responsible for the activity._





URI: [prov:Agent](http://www.w3.org/ns/prov#Agent)
Alias: agent

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProvenanceEvent](ProvenanceEvent.md) | A record of provenance activity describing an action on a schema component |  no  |







## Properties

* Range: [String](String.md)

* Required: True





## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | prov:Agent |
| native | pcdc:agent |




## LinkML Source

<details>
```yaml
name: agent
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent.agent
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: The person responsible for the activity.
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: prov:Agent
alias: agent
domain_of:
- ProvenanceEvent
range: string
required: true

```
</details>