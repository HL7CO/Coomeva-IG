# Tipo de relación de red - Coomeva - Guía de Implementación Coomeva v0.1.0

## ValueSet: Tipo de relación de red - Coomeva 

 **References** 

* [Afiliación de red - Coomeva](StructureDefinition-organization-affiliation-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "network-type-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/network-type-coomeva",
  "version" : "0.1.0",
  "name" : "NetworkTypeCoomevaVS",
  "title" : "Tipo de relación de red - Coomeva",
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
  "description" : "Catálogo propuesto para tipo de relación de red. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCatálogo propuesto para tipo de relación de red. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "compose" : {
    "include" : [{
      "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/network-type-coomeva"
    }]
  }
}

```
