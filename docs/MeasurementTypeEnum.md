# Enum: MeasurementTypeEnum 



URI: [MeasurementTypeEnum](MeasurementTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Weight | ncit:C81328 | The weight of a subject |
| Height | ncit:C164634 | The vertical measurement or distance from the base to the top of a subject or... |
| BMI | ncit:C138901 | The result of a body mass index measurement |
| BSA | ncit:C25157 | A measure of the 2-dimensional extent of the body surface (i |
| DLCO | ncit:C38083 | A measurement of carbon monoxide (CO) transfer from inspired gas to pulmonary... |
| Ejection Fraction | ncit:C99524 | The fraction of the left ventricular end diastolic volume ejected with each b... |
| FEF at 25-75% | ncit:C119546 | The mean forced expiratory flow rate at 25-75% of the forced vital capacity a... |
| FEV1 | ncit:C38084 | A test of lung function, the FEV1 is the volume exhaled during the first seco... |
| FVC | ncit:C111361 | The maximum volume of air that can be exhaled after forced maximum inhalation |
| QTc | ncit:C100391 | The time interval between the start of the Q wave and the end of the T wave i... |
| Shortening Fraction | ncit:C38020 | The fraction of the left ventricle diastolic dimension that is lost during sy... |
| Total Lung Capacity | ncit:C111325 | The total volume of air in the lungs after maximum inhalation |




## Slots

| Name | Description |
| ---  | --- |
| [measurement_type](measurement_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: MeasurementTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Weight:
    text: Weight
    description: The weight of a subject.
    meaning: ncit:C81328
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.measurement_type.Weight
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16004001'
    comments:
    - ''
  Height:
    text: Height
    description: The vertical measurement or distance from the base to the top of
      a subject or participant.
    meaning: ncit:C164634
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.measurement_type.Height
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16004002'
    comments:
    - ''
  BMI:
    text: BMI
    description: The result of a body mass index measurement.
    meaning: ncit:C138901
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.measurement_type.BMI
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16004003'
    comments:
    - ''
  BSA:
    text: BSA
    description: A measure of the 2-dimensional extent of the body surface (i.e.,
      the skin). Body surface area (BSA) can be calculated by mathematical formula
      or from a chart that relates height to weight. BSA is often an important factor
      in dosing.
    meaning: ncit:C25157
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.measurement_type.BSA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16004004'
    comments:
    - ''
  DLCO:
    text: DLCO
    description: A measurement of carbon monoxide (CO) transfer from inspired gas
      to pulmonary capillary blood. During the test, the subject inspires a gas containing
      CO and one or more tracer gases to allow determination of the gas exchanging
      capability of the lungs.
    meaning: ncit:C38083
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.DLCO
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  Ejection Fraction:
    text: Ejection Fraction
    description: The fraction of the left ventricular end diastolic volume ejected
      with each beat. The left ventricular ejection fraction is equal to the left
      ventricular stroke volume divided by the left ventricular end diastolic volume.
    meaning: ncit:C99524
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.Ejection Fraction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  FEF at 25-75%:
    text: FEF at 25-75%
    description: The mean forced expiratory flow rate at 25-75% of the forced vital
      capacity as a proportion of the predicted normal value.
    meaning: ncit:C119546
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.FEF at 25-75%
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  FEV1:
    text: FEV1
    description: A test of lung function, the FEV1 is the volume exhaled during the
      first second of a forced expiratory maneuver started from the level of total
      lung capacity. It is the most frequently used index for assessing bronchoconstriction
      or bronchodilatation.
    meaning: ncit:C38084
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.FEV1
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  FVC:
    text: FVC
    description: The maximum volume of air that can be exhaled after forced maximum
      inhalation.
    meaning: ncit:C111361
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.FVC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  QTc:
    text: QTc
    description: The time interval between the start of the Q wave and the end of
      the T wave in the cardiac cycle as corrected with a non-specified correction
      formula.
    meaning: ncit:C100391
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.QTc
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  Shortening Fraction:
    text: Shortening Fraction
    description: 'The fraction of the left ventricle diastolic dimension that is lost
      during systole; the measurement is calculated using the following formula: (end-diastolic
      dimension - end-systolic dimension) / end-diastolic dimension; the quotient
      is then multiplied by one hundred to be expressed as a percent.'
    meaning: ncit:C38020
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.Shortening Fraction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''
  Total Lung Capacity:
    text: Total Lung Capacity
    description: The total volume of air in the lungs after maximum inhalation.
    meaning: ncit:C111325
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.measurement_type.Total Lung Capacity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20005777'
    comments:
    - ''

```
</details>
