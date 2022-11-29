Example | API query string
:--- | :---
Look up a gender code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://hl7.org/fhir/administrative-gender&code=female`
Validate a gender code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$validate-code?url=http://hl7.org/fhir/administrative-gender&code=male`
Filter gender codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/administrative-gender&filter=male`
Look up an ethnicity code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=https://standards.digital.health.nz/ns/ethnic-group-level-4-code&code=42112`
Validate an ethnicity code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$validate-code?url=https://standards.digital.health.nz/ns/ethnic-group-level-4-code&code=42112`
Filter ethnicity codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/ethnic-group-level-4-code&filter=Chinese`
Look up an iwi code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=https://standards.digital.health.nz/ns/iwi-code&code=0113`
Validate an iwi code | `https://nzhts.digital.health.nz/fhir/CodeSystem/$validate-code?url=https://standards.digital.health.nz/ns/iwi-code&code=0113`
Filter iwi codes | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=https://nzhts.digital.health.nz/fhir/ValueSet/iwi-code&filter=Ngāti`