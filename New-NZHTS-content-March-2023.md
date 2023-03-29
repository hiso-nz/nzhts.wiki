Example | API query string
:---| :---
Country codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://hl7.org/fhir/ValueSet/iso3166-1-2`
Language codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/ValueSet/iso639-3`
No known medications | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://hl7.org/fhir/uv/ips/ValueSet/absent-or-unknown-medications-uv-ips`
ANZSCO | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/anzsco&filter=forest`
Maternity care | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=https://standards.digital.health.nz/ns/uterotonic-drugs-administered-status-code&code=3`
Medication status codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://hl7.org/fhir/ValueSet/reason-medication-status-codes`
DSM-IV | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/dsm-iv`
