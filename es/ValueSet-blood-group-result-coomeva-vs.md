# Resultados de grupo ABO y Rh - Coomeva - Guía de Implementación Coomeva v0.1.0

## ValueSet: Resultados de grupo ABO y Rh - Coomeva 

 **References** 

* [Grupo sanguíneo - Coomeva](StructureDefinition-observation-blood-group-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "blood-group-result-coomeva-vs",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/blood-group-result-coomeva-vs",
  "version" : "0.1.0",
  "name" : "BloodGroupResultCoomevaVS",
  "title" : "Resultados de grupo ABO y Rh - Coomeva",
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
  "description" : "Selección de conceptos para resultados de grupo abo y rh. Conserva los sistemas de origen y no redefine sus códigos.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSelección de conceptos para resultados de grupo abo y rh. Conserva los sistemas de origen y no redefine sus códigos.",
  "copyright" : "Selección: Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+. SNOMED CT © SNOMED International; aplican sus condiciones de licencia.",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "165743006"
      },
      {
        "code" : "165744000"
      },
      {
        "code" : "165745004"
      },
      {
        "code" : "165746003"
      },
      {
        "code" : "165747007"
      },
      {
        "code" : "165748002"
      }]
    }]
  }
}

```
