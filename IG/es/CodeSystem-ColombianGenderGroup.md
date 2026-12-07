# CodeSystem: Gender Group - Colombia - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Gender Group - Colombia 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Gender group Codes](ValueSet-ColombianGenderGroupCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianGenderGroup",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianGenderGroup",
  "version" : "0.1.0",
  "name" : "ColombianGenderGroup",
  "title" : "CodeSystem: Gender Group - Colombia",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-05-21",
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
  "description" : "Sistema de codificación de grupos de género aplicables a conceptos asistenciales (procedimientos, servicios, diagnósticos).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de grupos de género aplicables a conceptos asistenciales (procedimientos, servicios, diagnósticos).",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2006+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "01",
    "display" : "Hombre"
  },
  {
    "code" : "02",
    "display" : "Mujer"
  },
  {
    "code" : "03",
    "display" : "Indeterminado o Intersexual"
  }]
}

```
