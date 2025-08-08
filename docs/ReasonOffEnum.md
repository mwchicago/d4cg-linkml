# Enum: ReasonOffEnum 



URI: [ReasonOffEnum](ReasonOffEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Adverse Event | ncit:C41331 | Any unfavorable or unintended disease, sign, or symptom (including an abnorma... |
| Completion of Follow-Up | ncit:C178071 | The follow-up protocols were completed |
| Completion of Planned Therapy | ncit:C168935 | The end of the planned treatment |
| Death | ncit:C93546 | Specifies whether the life of an entity has ceased |
| Development of SNM | ncit:C4968 | A malignant neoplasm that arises from a pre-existing lower grade lesion, or a... |
| Disease Progression | ncit:C35571 | A clinical, pathologic, and/or molecular finding indicating that the course o... |
| Failure to Attain Remission | ncit:C178072 | Remission status was not attained |
| Ineligible | ncit:C40412 | The state or quality of being disqualified by law, rule, or provision |
| Lost to Follow-Up | ncit:C70740 | The subject was not available for follow-up procedures |
| Physician Decision | ncit:C48250 | A position, opinion or judgment reached after consideration by a physician wi... |
| Relapse | ncit:C38155 | The return of a disease after a period of remission |
| Study Discontinuation | ncit:C142444 | The act of concluding participation by an enrolled subject prior to completio... |
| Subject Non-Compliance | ncit:C91752 | Failure of a patient to follow medical advice, take medication as directed, o... |
| Subject/Guardian Refused Further Treatment | ncit:C168934 | The subject or their guardian has refused further treatment |
| Withdrawal of Consent | ncit:C48271 | When the permission to do something is rescinded or withdrawn |




## Slots

| Name | Description |
| ---  | --- |
| [reason_off](reason_off.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ReasonOffEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Adverse Event:
    text: Adverse Event
    description: Any unfavorable or unintended disease, sign, or symptom (including
      an abnormal laboratory finding) that is temporally associated with the use of
      a medical treatment or procedure, and that may or may not be considered related
      to the medical treatment or procedure. Such events can be related to the intervention,
      dose, route of administration, patient, or caused by an interaction with another
      drug(s) or procedure(s).
    meaning: ncit:C41331
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Adverse Event
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Completion of Follow-Up:
    text: Completion of Follow-Up
    description: The follow-up protocols were completed.
    meaning: ncit:C178071
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Completion of Follow-Up
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Completion of Planned Therapy:
    text: Completion of Planned Therapy
    description: The end of the planned treatment.
    meaning: ncit:C168935
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Completion of Planned
            Therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Death:
    text: Death
    description: Specifies whether the life of an entity has ceased.
    meaning: ncit:C93546
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Death
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Development of SNM:
    text: Development of SNM
    description: A malignant neoplasm that arises from a pre-existing lower grade
      lesion, or as a result of a primary lesion that has spread to secondary sites,
      or due to a complication of a cancer treatment.
    meaning: ncit:C4968
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Development of SNM
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Disease Progression:
    text: Disease Progression
    description: A clinical, pathologic, and/or molecular finding indicating that
      the course of a disease is worsening in terms of extent or severity.
    meaning: ncit:C35571
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Disease Progression
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Failure to Attain Remission:
    text: Failure to Attain Remission
    description: Remission status was not attained.
    meaning: ncit:C178072
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Failure to Attain Remission
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Ineligible:
    text: Ineligible
    description: The state or quality of being disqualified by law, rule, or provision.
    meaning: ncit:C40412
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Ineligible
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Lost to Follow-Up:
    text: Lost to Follow-Up
    description: The subject was not available for follow-up procedures.
    meaning: ncit:C70740
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Lost to Follow-Up
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Physician Decision:
    text: Physician Decision
    description: A position, opinion or judgment reached after consideration by a
      physician with reference to subject.
    meaning: ncit:C48250
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Physician Decision
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Relapse:
    text: Relapse
    description: The return of a disease after a period of remission.
    meaning: ncit:C38155
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Relapse
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Study Discontinuation:
    text: Study Discontinuation
    description: 'The act of concluding participation by an enrolled subject prior
      to completion of all protocol-required elements in a trial. NOTE: Four categories
      of discontinuation are distinguished: a) dropout: Active discontinuation by
      a subject (also a noun referring to such a discontinued subject); b) investigator
      initiated discontinuation (e.g., for cause); c) loss to follow-up: cessation
      of participation without notice or action by the subject; d) sponsor initiated
      discontinuation. Note that subject discontinuation does not necessarily imply
      exclusion of subject data from analysis. "Termination of subject" has a history
      of synonymous use, but is now considered nonstandard. [After ICH E3, section
      10.1 and FDA Guidance for Industry: Submission of Abbreviated Reports & Synopses
      in Support of Marketing Applications, IV A]'
    meaning: ncit:C142444
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Study Discontinuation
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Subject Non-Compliance:
    text: Subject Non-Compliance
    description: Failure of a patient to follow medical advice, take medication as
      directed, or adhere to a prescribed course of treatment.
    meaning: ncit:C91752
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Subject Non-Compliance
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Subject/Guardian Refused Further Treatment:
    text: Subject/Guardian Refused Further Treatment
    description: The subject or their guardian has refused further treatment.
    meaning: ncit:C168934
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Subject/Guardian Refused
            Further Treatment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''
  Withdrawal of Consent:
    text: Withdrawal of Consent
    description: When the permission to do something is rescinded or withdrawn.
    meaning: ncit:C48271
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.OffProtocolTherapyOrStudy.reason_off.Withdrawal of Consent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '13005777'
    comments:
    - ''

```
</details>
