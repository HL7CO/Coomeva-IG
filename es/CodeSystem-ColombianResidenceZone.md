# CodeSystem: Colombian Residence Zone - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Residence Zone 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Residence Zone Codes](ValueSet-ColombianResidenceZoneCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianResidenceZone",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianResidenceZone",
  "version" : "0.1.0",
  "name" : "ColombianResidenceZone",
  "title" : "CodeSystem: Colombian Residence Zone",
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
  "description" : "Codificación de zona de residencia en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de tipo de zona de residencia en Colombia, utilizado en las *Extensiones FHIR* asociadas con el tipo de dato *Address*.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "01",
    "display" : "Urbana"
  },
  {
    "code" : "02",
    "display" : "Rural"
  }]
}

```
