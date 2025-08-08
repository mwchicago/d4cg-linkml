

# Slot: description 


_Optional free-text description of the ProvenanceEvent._





URI: [rdfs:comment](rdfs:comment)
Alias: description

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProvenanceEvent](ProvenanceEvent.md) | A record of provenance activity describing an action on a schema component |  no  |







## Properties

* Range: [String](String.md)





## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | rdfs:comment |
| native | pcdc:description |




## LinkML Source

<details>
```yaml
name: description
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent.description
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: Optional free-text description of the ProvenanceEvent.
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: rdfs:comment
alias: description
domain_of:
- ProvenanceEvent
range: string
required: false

```
</details>