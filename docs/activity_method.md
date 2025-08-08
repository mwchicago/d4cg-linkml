

# Slot: activity_method 


_How the provenance activity was carried out._





URI: [prov:used](http://www.w3.org/ns/prov#used)
Alias: activity_method

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProvenanceEvent](ProvenanceEvent.md) | A record of provenance activity describing an action on a schema component |  no  |







## Properties

* Range: [ActivityMethodEnum](ActivityMethodEnum.md)

* Required: True





## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | prov:used |
| native | pcdc:activity_method |




## LinkML Source

<details>
```yaml
name: activity_method
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent.activity_method
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: How the provenance activity was carried out.
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: prov:used
alias: activity_method
domain_of:
- ProvenanceEvent
range: ActivityMethodEnum
required: true

```
</details>