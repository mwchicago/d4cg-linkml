

# Slot: bm_pct_blasts_at_response 



URI: [ncit:C168959](http://purl.obolibrary.org/obo/NCIT_C168959)
Alias: bm_pct_blasts_at_response

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168959 |
| native | pcdc:bm_pct_blasts_at_response |




## LinkML Source

<details>
```yaml
name: bm_pct_blasts_at_response
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.bm_pct_blasts_at_response
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168959
alias: bm_pct_blasts_at_response
domain_of:
- SubjectResponse
range: decimal
required: false
multivalued: true

```
</details>