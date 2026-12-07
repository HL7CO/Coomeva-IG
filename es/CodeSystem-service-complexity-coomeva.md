# Complejidad del servicio - Coomeva - Guía de Implementación Coomeva v0.1.0

## CodeSystem: Complejidad del servicio - Coomeva 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Complejidad del servicio - Coomeva](ValueSet-service-complexity-coomeva.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "service-complexity-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/service-complexity-coomeva",
  "version" : "0.1.0",
  "name" : "ServiceComplexityCoomevaCS",
  "title" : "Complejidad del servicio - Coomeva",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-07T08:51:37-05:00",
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
  "description" : "Catálogo propuesto para complejidad del servicio. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCatálogo propuesto para complejidad del servicio. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "baja",
    "display" : "Baja",
    "definition" : "Complejidad baja según clasificación operativa de la fuente."
  },
  {
    "code" : "media",
    "display" : "Media",
    "definition" : "Complejidad media según clasificación operativa de la fuente."
  },
  {
    "code" : "alta",
    "display" : "Alta",
    "definition" : "Complejidad alta según clasificación operativa de la fuente. No equivale automáticamente a niveles I a IV."
  }]
}

```
