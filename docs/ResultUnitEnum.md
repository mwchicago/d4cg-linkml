# Enum: ResultUnitEnum 



URI: [ResultUnitEnum](ResultUnitEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| kg | ncit:C28252 | A basic SI unit of mass |
| cm | ncit:C49668 | A basic unit of length in the former CGS version of metric system, equal to o... |
| kg/m2 | ncit:C49671 | The SI derived unit of spread rate of a substance by mass, used also as a mea... |
| m2 | ncit:C42569 | A SI unit of area measurement equal to a square whose sides are one meter lon... |
| Not Reported | ncit:C43234 | Not provided or available |
| % | ncit:C48570 | A unit for expressing a number as a fraction of hundred (on the basis of a ra... |
| count/mm3 | ncit:C173275 | A count of items per cubic millimeter of sample |
| g/dL | ncit:C64783 | A unit of mass concentration defined as the concentration of one gram of a su... |
| IU/L | ncit:C67376 | Unit of arbitrary substance concentration (biologic activity concentration) d... |
| mcg/mL | ncit:C64572 | A metric unit of mass concentration defined as the concentration of one gram ... |
| mg/L | ncit:C64572 | A metric unit of mass concentration defined as the concentration of one gram ... |
| mm/h | ncit:C67419 | A unit of both speed (scalar) and velocity (vector), defined as the distance ... |
| ng/mL | ncit:C67306 | A unit of mass concentration defined as the concentration of one microgram of... |
| U/L | ncit:C67456 | An arbitrary unit of substance concentration equal to the concentration at wh... |
| uIU/mL | ncit:C67405 | Unit of arbitrary substance concentration (biologic activity concentration) d... |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| mL | ncit:C28254 | A unit of volume equal to one millionth (10E-6) of a cubic meter, one thousan... |
| Number of events | ncit:C130057 | A measurement of the total number of events that have occurred |
| Intensity | ncit:C25539 | The degree or magnitude of strength, energy, or feeling |




## Slots

| Name | Description |
| ---  | --- |
| [result_unit](result_unit.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ResultUnitEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  kg:
    text: kg
    description: A basic SI unit of mass. It is defined as the mass of an international
      prototype in the form of a platinum-iridium cylinder kept at Sevres in France.
      A kilogram is equal to 1,000 grams and 2.204 622 6 pounds.
    meaning: ncit:C28252
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_unit.kg
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16007001'
    comments:
    - ''
  cm:
    text: cm
    description: A basic unit of length in the former CGS version of metric system,
      equal to one hundredth of a meter or approximately 0.393 700 787 inch.
    meaning: ncit:C49668
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_unit.cm
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16007002'
    comments:
    - ''
  kg/m2:
    text: kg/m2
    description: The SI derived unit of spread rate of a substance by mass, used also
      as a measure of area density and as a dose calculation unit.
    meaning: ncit:C49671
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_unit.kg/m2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16007003'
    comments:
    - ''
  m2:
    text: m2
    description: A SI unit of area measurement equal to a square whose sides are one
      meter long. Square meter is equal to 10,000 square centimeters; 0.01 are; 1.196
      square yards; 10.76 square feet; 1550 square inches.
    meaning: ncit:C42569
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.VitalsAndAnthropometrics.result_unit.m2
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '16007004'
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
          entity: pcdc.MinimalResidualDisease.result_unit.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34007999'
    comments:
    - ''
  '%':
    text: '%'
    description: A unit for expressing a number as a fraction of hundred (on the basis
      of a rate or proportion per hundred).
    meaning: ncit:C48570
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.MinimalResidualDisease.result_unit.%
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34007001'
    comments:
    - ''
  count/mm3:
    text: count/mm3
    description: A count of items per cubic millimeter of sample.
    meaning: ncit:C173275
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.count/mm3
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  g/dL:
    text: g/dL
    description: A unit of mass concentration defined as the concentration of one
      gram of a substance per unit volume of the mixture equal to one deciliter (100
      milliliters). The concept also refers to the metric unit of mass density (volumic
      mass) defined as the density of substance which mass equal to one gram occupies
      the volume one deciliter.
    meaning: ncit:C64783
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.g/dL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  IU/L:
    text: IU/L
    description: Unit of arbitrary substance concentration (biologic activity concentration)
      defined as the concentration of one international unit per one liter of the
      system volume.
    meaning: ncit:C67376
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.IU/L
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  mcg/mL:
    text: mcg/mL
    description: A metric unit of mass concentration defined as the concentration
      of one gram of a substance per unit volume of the mixture equal to one cubic
      meter. The concept also refers to the metric unit of mass density (volumic mass)
      defined as the density of a substance which mass equal to one gram occupies
      the volume of one cubic meter.
    meaning: ncit:C64572
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.mcg/mL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  mg/L:
    text: mg/L
    description: A metric unit of mass concentration defined as the concentration
      of one gram of a substance per unit volume of the mixture equal to one cubic
      meter. The concept also refers to the metric unit of mass density (volumic mass)
      defined as the density of a substance which mass equal to one gram occupies
      the volume of one cubic meter.
    meaning: ncit:C64572
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.mg/L
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  mm/h:
    text: mm/h
    description: A unit of both speed (scalar) and velocity (vector), defined as the
      distance of one millimeter travelled per unit time equal to one hour.
    meaning: ncit:C67419
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.mm/h
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  ng/mL:
    text: ng/mL
    description: A unit of mass concentration defined as the concentration of one
      microgram of a substance per unit volume of the mixture equal to one liter.
      The concept also refers to the unit of mass density (volumetric mass) defined
      as the density of a substance which mass equal to one microgram occupies the
      volume of one liter.
    meaning: ncit:C67306
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.ng/mL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  U/L:
    text: U/L
    description: An arbitrary unit of substance concentration equal to the concentration
      at which one liter of mixture contains one unit of a substance.
    meaning: ncit:C67456
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.U/L
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
    comments:
    - ''
  uIU/mL:
    text: uIU/mL
    description: Unit of arbitrary substance concentration (biologic activity concentration)
      defined as the concentration of one millionth of international unit per one
      milliliter of system volume.
    meaning: ncit:C67405
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.result_unit.uIU/mL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17011777'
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
          entity: pcdc.MinimalResidualDisease.result_unit.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '34007888'
    comments:
    - ''
  mL:
    text: mL
    description: A unit of volume equal to one millionth (10E-6) of a cubic meter,
      one thousandth of a liter, one cubic centimeter, or 0.061023 7 cubic inch. A
      cubic centimeter is the CGS unit of volume.
    meaning: ncit:C28254
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.result_unit.mL
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20008002'
    comments:
    - ''
  Number of events:
    text: Number of events
    description: A measurement of the total number of events that have occurred.
    meaning: ncit:C130057
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.result_unit.Number of events
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21008001'
    comments:
    - ''
  Intensity:
    text: Intensity
    description: The degree or magnitude of strength, energy, or feeling.
    meaning: ncit:C25539
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Immunohistochemistry.result_unit.Intensity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '21008002'
    comments:
    - ''

```
</details>
