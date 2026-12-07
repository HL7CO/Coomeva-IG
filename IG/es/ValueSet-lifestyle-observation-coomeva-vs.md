# Observaciones de hábitos - Coomeva - Guía de Implementación Coomeva v0.1.0

## ValueSet: Observaciones de hábitos - Coomeva 

 **References** 

* [Hábitos y estilo de vida - Coomeva](StructureDefinition-observation-lifestyle-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "lifestyle-observation-coomeva-vs",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/lifestyle-observation-coomeva-vs",
  "version" : "0.1.0",
  "name" : "LifestyleObservationCoomevaVS",
  "title" : "Observaciones de hábitos - Coomeva",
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
  "description" : "Selección de conceptos para observaciones de hábitos. Conserva los sistemas de origen y no redefine sus códigos.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSelección de conceptos para observaciones de hábitos. Conserva los sistemas de origen y no redefine sus códigos.",
  "copyright" : "Selección: Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+. LOINC © Regenstrief Institute; seleccionar el concepto específico por hábito y método.",
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "concept" : [{
        "code" : "72166-2"
      },
      {
        "code" : "68516-4"
      },
      {
        "code" : "93832-4"
      }]
    },
    {
      "system" : "http://loinc.org"
    }]
  }
}

```
