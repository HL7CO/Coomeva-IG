# CodeSystem: Colombian Disability Classification - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Disability Classification 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Disability ClassificationCodes](ValueSet-ColombianDisabilityClassificationCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianDisabilityClassification",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianDisabilityClassification",
  "version" : "0.1.0",
  "name" : "ColombianDisabilityClassification",
  "title" : "CodeSystem: Colombian Disability Classification",
  "status" : "active",
  "experimental" : false,
  "date" : "2024-11-19",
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
  "description" : "Codificación de clasificación general de discapacidad para pacientes en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de clasificación general de discapacidad de pacientes en Colombia, utilizado en una *Extensión del recurso FHIR Patient*. Debido a que esta codificación no ofrece la semántica suficiente, se recomienda el uso del recurso *FHIR Condition* para describir el detalle de la condición de discapacidad de un paciente.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 8,
  "concept" : [{
    "code" : "01",
    "display" : "Discapacidad física"
  },
  {
    "code" : "02",
    "display" : "Discapacidad visual"
  },
  {
    "code" : "03",
    "display" : "Discapacidad auditiva"
  },
  {
    "code" : "04",
    "display" : "Discapacidad intelectual"
  },
  {
    "code" : "05",
    "display" : "Discapacidad sicosocial"
  },
  {
    "code" : "06",
    "display" : "Sordoceguera"
  },
  {
    "code" : "07",
    "display" : "Discapacidad múltiple"
  },
  {
    "code" : "08",
    "display" : "Sin discapacidad"
  }]
}

```
