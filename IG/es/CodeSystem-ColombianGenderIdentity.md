# CodeSystem: Colombian Gender Identity - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Gender Identity 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Gender Identity Codes](ValueSet-ColombianGenderIdentityCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianGenderIdentity",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianGenderIdentity",
  "version" : "0.1.0",
  "name" : "ColombianGenderIdentity",
  "title" : "CodeSystem: Colombian Gender Identity",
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
  "description" : "Codificación de identidad de género en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador general de identidad de género de personas en Colombia, utilizado en *Extensiones FHIR* asociadas con el recurso *Patient*.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "01",
    "display" : "Masculino"
  },
  {
    "code" : "02",
    "display" : "Femenino"
  },
  {
    "code" : "03",
    "display" : "Transgénero"
  },
  {
    "code" : "04",
    "display" : "Neutro"
  },
  {
    "code" : "05",
    "display" : "No lo declara"
  }]
}

```
