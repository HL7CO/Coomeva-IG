# CodeSystem: Clasificación de Triage. - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Clasificación de Triage. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Clasificación de Triage.](ValueSet-ClaseTriageCodigos.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ClaseTriage",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ClaseTriage",
  "version" : "0.1.0",
  "name" : "ClaseTriage",
  "title" : "CodeSystem: Clasificación de Triage.",
  "status" : "active",
  "experimental" : false,
  "date" : "2021-09-21",
  "publisher" : "Coomeva Medicina Prepagada",
  "contact" : [{
    "name" : "Coomeva Medicina Prepagada",
    "telecom" : [{
      "system" : "url",
      "value" : "https://medicinaprepagada.coomeva.com.co/"
    }]
  },
  {
    "telecom" : [{
      "system" : "url",
      "value" : "https://medicinaprepagada.coomeva.com.co"
    }]
  },
  {
    "name" : "HL7 Colombia",
    "telecom" : [{
      "system" : "url",
      "value" : "http://hl7co.org"
    },
    {
      "system" : "email",
      "value" : "info@hl7co.org"
    }]
  }],
  "description" : "Código de clasificación del Triage para un encuentro de urgencias en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de clasificación de Triage para encuentros de atención en urgencias en Colombia.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2024+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "01",
    "display" : "Triage I"
  },
  {
    "code" : "02",
    "display" : "Triage II"
  },
  {
    "code" : "03",
    "display" : "Triage III"
  },
  {
    "code" : "04",
    "display" : "Triage IV"
  },
  {
    "code" : "05",
    "display" : "Triage V"
  }]
}

```
