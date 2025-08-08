

# Slot: time_period_submitter_id 



URI: []()
Alias: time_period_submitter_id

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [VitalsAndAnthropometrics](VitalsAndAnthropometrics.md) |  |  no  |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |
| [FunctionTest](FunctionTest.md) |  |  no  |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |
| [SubjectResponse](SubjectResponse.md) |  |  no  |
| [CellularImmunotherapy](CellularImmunotherapy.md) |  |  no  |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |
| [Immunohistochemistry](Immunohistochemistry.md) |  |  no  |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |
| [Staging](Staging.md) |  |  no  |
| [Medication](Medication.md) |  |  no  |
| [Diagnosis](Diagnosis.md) |  |  no  |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |
| [OffProtocolTherapyOrStudy](OffProtocolTherapyOrStudy.md) |  |  no  |







## Properties

* Range: [String](String.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 13003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:time_period_submitter_id |




## LinkML Source

<details>
```yaml
name: time_period_submitter_id
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy.time_period_submitter_id
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '13003000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: time_period_submitter_id
domain_of:
- OffProtocolTherapyOrStudy
- SurvivalCharacteristics
- VitalsAndAnthropometrics
- LaboratoryTest
- GeneticAnalysis
- FunctionTest
- Immunohistochemistry
- Diagnosis
- Staging
- DiseaseSiteAssessment
- DiseaseCharacteristics
- BiopsyAndSurgicalProcedures
- Medication
- ProtocolTreatmentModifications
- RadiationTherapy
- StemCellTransplant
- TransfusionMedicineProcedure
- CellularImmunotherapy
- SubjectResponse
- MinimalResidualDisease
range: string
required: false
multivalued: true

```
</details>