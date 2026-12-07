# CodeSystem: Colombian Legal Nature Type - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Legal Nature Type 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Legal Nature Type](ValueSet-ColombianLegalNatureTypeCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianLegalNatureType",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianLegalNatureType",
  "version" : "0.1.0",
  "name" : "ColombianLegalNatureType",
  "title" : "CodeSystem: Colombian Legal Nature Type",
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
  "description" : "Sistema de codificación de naturaleza jurídica de organizaiciones en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de tipo de naturaleza jurídica de organizaciones en Colombia (privada, pública, empresa social del estado, mixta), según la información registrada en el REPS.",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "PRIV",
    "display" : "Privada"
  },
  {
    "code" : "PUB",
    "display" : "Pública"
  },
  {
    "code" : "ESE",
    "display" : "Empresa Social del Estado"
  },
  {
    "code" : "MIX",
    "display" : "Mixta"
  }]
}

```
