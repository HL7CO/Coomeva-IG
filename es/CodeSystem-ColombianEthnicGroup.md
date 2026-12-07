# CodeSystem: Colombia Ethnic Group - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombia Ethnic Group 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Ethnic Group Codes](ValueSet-ColombianEthnicGroupCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianEthnicGroup",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianEthnicGroup",
  "version" : "0.1.0",
  "name" : "ColombianEthnicGroup",
  "title" : "CodeSystem: Colombia Ethnic Group",
  "status" : "active",
  "experimental" : false,
  "date" : "2016-11-04",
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
  "description" : "Codificación de clasificación general de grupos étnicos en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador general de grupos  étnicos en Colombia, utilizado en *Extensiones FHIR* asociadas con el recurso *Patient*.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "1",
    "display" : "Indigena"
  },
  {
    "code" : "2",
    "display" : "ROM (Gitano)"
  },
  {
    "code" : "3",
    "display" : "Raizal (Archipielago San Andrés y Providencia)"
  },
  {
    "code" : "4",
    "display" : "Palenquero de San Basilio"
  },
  {
    "code" : "5",
    "display" : "Negro(a) o mulato(a) o afrocolombiano(a) o afrodescendiente"
  },
  {
    "code" : "6",
    "display" : "Otras etnias"
  },
  {
    "code" : "99",
    "display" : "Ninguna de las anteriores"
  }]
}

```
