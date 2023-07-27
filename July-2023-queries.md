Example | API query string
:---| :---
Look up a MedDRA code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://terminology.hl7.org/CodeSystem/mdr-26-0&code=10000040`
Validate a MedDRA code (VS) | `https://nzhts.digital.health.nz/fhir/ValueSet/meddra-code-26-0/$validate-code?system=http://terminology.hl7.org/CodeSystem/mdr-26-0&code=10000040`
Validate a MedDRA code (CS) | `https://nzhts.digital.health.nz/fhir/CodeSystem/$validate-code?url=http://terminology.hl7.org/CodeSystem/mdr-26-0&code=10000040`
Filter MedDRA codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/meddra-code-26-0&filter=lift`
Query Read to SNOMED map | `https://nzhts.digital.health.nz/fhir/ConceptMap/$translate?url=https://nzhts.digital.health.nz/fhir/ConceptMap/read-snomed-map&system=http://read.info/readv2&code=R090400`
Medication status codes | `[https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://hl7.org/fhir/ValueSet/reason-medication-status-codes`
Query SNOMED to Read map | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/dsm-iv](https://nzhts.digital.health.nz/fhir/ConceptMap/$translate?url=https://nzhts.digital.health.nz/fhir/ConceptMap/snomed-read-map&system=http://snomed.info/sct&code=51197009)`
