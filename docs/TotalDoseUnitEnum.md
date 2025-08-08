# Enum: TotalDoseUnitEnum 



URI: [TotalDoseUnitEnum](TotalDoseUnitEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| IU | ncit:C48579 | The unitage assigned by the WHO to International Biological Standards - subst... |
| IU/m2 | ncit:C67378 | A dose calculation unit expressed as a number of arbitrary units of biologica... |
| mg | ncit:C28253 | A metric unit of mass equal to one thousandth of a gram or 1000 micrograms |
| mg/kilo | ncit:C67401 | A unit of a mass fraction expressed as a number of milligrams of substance pe... |
| mg/m2 | ncit:C67402 | A metric unit of areal density equal to approximately 2 |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [total_dose_unit](total_dose_unit.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TotalDoseUnitEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  IU:
    text: IU
    description: The unitage assigned by the WHO to International Biological Standards
      - substances, classed as biological according to the criteria provided by WHO
      Expert Committee on Biological Standardization (e.g. hormones, enzymes, and
      vaccines), to enable the results of biological and immunological assay procedures
      to be expressed in the same way throughout the world. The definition of an international
      unit is generally arbitrary and technical, and has to be officially approved
      by the International Conference for Unification of Formulae.
    meaning: ncit:C48579
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.IU
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015777'
    comments:
    - ''
  IU/m2:
    text: IU/m2
    description: A dose calculation unit expressed as a number of arbitrary units
      of biological activity (International Units) of substance per square meter of
      body surface area.
    meaning: ncit:C67378
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.IU/m2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015777'
    comments:
    - ''
  mg:
    text: mg
    description: A metric unit of mass equal to one thousandth of a gram or 1000 micrograms.
      One milligram equals approximately 0.015 432 grain or 35.274 x 10E-6 ounce.
    meaning: ncit:C28253
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.mg
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015777'
    comments:
    - ''
  mg/kilo:
    text: mg/kilo
    description: A unit of a mass fraction expressed as a number of milligrams of
      substance per kilogram of mixture. The unit is also used as a dose calculation
      unit.
    meaning: ncit:C67401
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.mg/kilo
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015777'
    comments:
    - ''
  mg/m2:
    text: mg/m2
    description: A metric unit of areal density equal to approximately 2.94935E-5
      ounce per square yard. Also used as a dose calculation unit.
    meaning: ncit:C67402
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.mg/m2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015777'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015888'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Medication.total_dose_unit.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '27015999'
    comments:
    - ''

```
</details>
