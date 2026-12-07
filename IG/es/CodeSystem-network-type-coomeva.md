# Tipo de relación de red - Coomeva - Guía de Implementación Coomeva v0.1.0

## CodeSystem: Tipo de relación de red - Coomeva 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Tipo de relación de red - Coomeva](ValueSet-network-type-coomeva.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "network-type-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/network-type-coomeva",
  "version" : "0.1.0",
  "name" : "NetworkTypeCoomevaCS",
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
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "propia",
    "display" : "Propia",
    "definition" : "Vínculo de prestación dentro de la red propia; no implica subordinación societaria."
  },
  {
    "code" : "externa",
    "display" : "Externa",
    "definition" : "Vínculo con prestador externo a la red propia."
  },
  {
    "code" : "aliada",
    "display" : "Aliada",
    "definition" : "Vínculo con prestador reconocido como aliado en el acuerdo de red."
  }]
}

```
