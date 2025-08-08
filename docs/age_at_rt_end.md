

# Slot: age_at_rt_end 



URI: [ncit:C172696](http://purl.obolibrary.org/obo/NCIT_C172696)
Alias: age_at_rt_end

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172696 |
| native | pcdc:age_at_rt_end |




## LinkML Source

<details>
```yaml
name: age_at_rt_end
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.age_at_rt_end
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29003000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172696
alias: age_at_rt_end
domain_of:
- RadiationTherapy
range: integer
required: false
multivalued: true

```
</details>