

# Slot: honest_broker_subject_id 



URI: [ncit:C168949](http://purl.obolibrary.org/obo/NCIT_C168949)
Alias: honest_broker_subject_id

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [VitalsAndAnthropometrics](VitalsAndAnthropometrics.md) |  |  no  |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |
| [StudySubject](StudySubject.md) |  |  no  |
| [DataContributorSubject](DataContributorSubject.md) |  |  no  |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |
| [Biospecimen](Biospecimen.md) |  |  no  |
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
| [Timing](Timing.md) |  |  no  |
| [Diagnosis](Diagnosis.md) |  |  no  |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |
| [FamilyMedicalHistory](FamilyMedicalHistory.md) |  |  no  |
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
| sequence_group | 10001000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168949 |
| native | pcdc:honest_broker_subject_id |




## LinkML Source

<details>
```yaml
name: honest_broker_subject_id
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DataContributorSubject.honest_broker_subject_id
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '10001000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168949
alias: honest_broker_subject_id
domain_of:
- DataContributorSubject
- StudySubject
- Timing
- OffProtocolTherapyOrStudy
- SurvivalCharacteristics
- FamilyMedicalHistory
- VitalsAndAnthropometrics
- LaboratoryTest
- GeneticAnalysis
- Biospecimen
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