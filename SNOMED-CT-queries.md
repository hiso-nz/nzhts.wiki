Example | API query string
:--- | :---
Look up a clinical finding concept | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=404684003`
Look up a procedure concept | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=427623005`
Look up a medicinal product, including some properties | `https://nzhts.digital.health.nz/fhir/CodeSystem/$lookup?system=http://snomed.info/sct&code=322236009&property=normalForm&property=sufficientlyDefined`
Check if one concept subsumes another | `https://nzhts.digital.health.nz/fhir/CodeSystem/$subsumes?system=http://snomed.info/sct&codeA=50043002&codeB=195967001`
Check if one concept is subsumed by another | `https://nzhts.digital.health.nz/fhir/CodeSystem/$subsumes?system=http://snomed.info/sct&codeA=195967001&codeB=50043002`
Expand an intensionally defined value set using expression constraint language (ECL) | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/<<27624003&count=20`
Medicinal products containing caffeine | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/< 763158003 \|Medicinal product (product)\|:<<127489000\|Has active ingredient (attribute)\| = << 255641001 \|Caffeine (substance)\|`
ONE | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/%3C%20763158003%20|Medicinal%20product%20(product)|%20:%20%3C%3C%20127489000%20|Has%20active%20ingredient%20(attribute)|%20=%20%3C%3C%20255641001%20|Caffeine%20(substance)|`
Expand an intensionally defined value set using the is-a relationship | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=isa/27624003&count=20&json=true`Filter an ECL value set on a clinical term | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/<< 763158003&filter=aspirin`
Validate a code against an implicit value set, also checking the display term | `https://nzhts.digital.health.nz/fhir/ValueSet/$validate-code?url=http://snomed.info/sct?fhir_vs=ecl/<< 34014006&code=840539006&display=COVID-19`
List all SNOMED concepts mapped to ICD-O | `https://nzhts.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct?fhir_vs=ecl/^446608001&count=20`
List all New Zealand simple reference sets | `https://snomednz.digital.health.nz/MAIN/SNOMEDCT-NZ/concepts?ecl=< 50501000210100&json=true`
List the emergency department chief presenting complaint reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/71000210108&count=10&json=true`
List the emergency department diagnosis reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/61000210102&count=10&json=true`
List the emergency department procedure reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/321000210102&count=10&json=true`
List the smoking status reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72741000210106&json=true`
List the smoking intervention reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72731000210103`
List the vaping status reference set | `https://snomednz.digital.health.nz/fhir/ValueSet/$expand?url=http://snomed.info/sct/21000210109?fhir_vs=refset/72721000210100&json=true`