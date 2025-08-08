

# Slot: age_at_function_test 



URI: [ncit:C185624](http://purl.obolibrary.org/obo/NCIT_C185624)
Alias: age_at_function_test

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FunctionTest](FunctionTest.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 20002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185624 |
| native | pcdc:age_at_function_test |




## LinkML Source

<details>
```yaml
name: age_at_function_test
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.FunctionTest.age_at_function_test
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '20002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185624
alias: age_at_function_test
domain_of:
- FunctionTest
range: integer
required: false
multivalued: true

```
</details>