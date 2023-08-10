Example | API query string
:--- | :---
Medicinal products containing caffeine | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/< 763158003 \|Medicinal product (product)\|:<<127489000\|Has active ingredient (attribute)\| = << 255641001 \|Caffeine (substance)\|`
Expand an intensionally defined value set using the is-a relationship | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=isa/27624003&count=20&json=true`
Filter an ECL value set on a clinical term | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/<< 763158003&filter=aspirin`
Validate a code | `https://snomednz.digital.health.nz/fhir/CodeSystem/$validate-code?url=http://snomed.info/sct&code=128053003`
Validate a code against an implicit value set, also checking the display term | `https://snomednz.digital.health.nz/fhir/ValueSet/$validate-code?url=http://snomed.info/sct?fhir_vs=ecl/<< 34014006&code=840539006&display=COVID-19`
Another validation example | `https://snomednz.digital.health.nz/fhir/ValueSet/$validate-code?url=http://snomed.info/sct?fhir_vs=ecl/<< 34014006&coding=http://snomed.info/sct|840539006&display=COVID-19`
List all SNOMED concepts mapped to ICD-O | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/^446608001&count=20`
All New Zealand simple reference sets | `https://snomednz.digital.health.nz/MAIN/SNOMEDCT-NZ/concepts?ecl=< 50501000210100&json=true`
List the emergency department chief presenting complaint reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/71000210108&count=10&json=true`
List the emergency department diagnosis reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/61000210102&count=10&json=true`
List the emergency department procedure reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/321000210102&count=10&json=true`
List the smoking status reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72741000210106&json=true`
List the smoking intervention reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72731000210103`
List the vaping status reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72721000210100&json=true`
List substances and products | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/< 105590001\|Substance (substance)\| or < 20373873005\|Pharmaceutical / biologic product (product)\|&count=20`