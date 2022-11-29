Example | API query string
:--- | :---
Look up a clinical finding concept | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=404684003`
Look up a procedure concept | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=427623005`
Lookup of medicinal product, including some properties | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=322236009&property=normalForm&property=sufficientlyDefined`
Check if one concept subsumes another | `https://nzhts.digital.health.nz/fhir/CodeSystem/$subsumes?system=http://snomed.info/sct&codeA=50043002&codeB=195967001`
Check if one concept is subsumed by another | `https://nzhts.digital.health.nz/fhir/CodeSystem/$subsumes?system=http://snomed.info/sct&codeA=195967001&codeB=50043002`
Expand an intensionally defined value set using expression constraint language (ECL) | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/<<27624003&count=20`
Filter an ECL value set on a clinical term | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/<< 763158003&filter=aspirin`
Validate a code against an implicit value set, also checking the display term | `https://nzhts.digital.health.nz/fhir/ValueSet/$validate-code?url=http://snomed.info/sct?fhir_vs=ecl/<< 34014006&code=840539006&display=COVID-19`
List all SNOMED concepts mapped to ICD-O | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/^446608001&count=20`