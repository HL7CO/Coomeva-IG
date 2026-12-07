# CodeSystem: Entorno donde se realiza la atención - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Entorno donde se realiza la atención 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Entorno donde se realiza la atención](ValueSet-EntornoAtencionCodigos.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "EntornoAtencion",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/EntornoAtencion",
  "version" : "0.1.0",
  "name" : "EntornoAtencion",
  "title" : "CodeSystem: Entorno donde se realiza la atención",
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
  "description" : "Sistema de codificación de entorno donde se realiza la atención",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador entorno donde se realiza la atención",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "01",
    "display" : "Hogar"
  },
  {
    "code" : "02",
    "display" : "Comunitario"
  },
  {
    "code" : "03",
    "display" : "Escolar"
  },
  {
    "code" : "04",
    "display" : "Laboral"
  },
  {
    "code" : "05",
    "display" : "Institucional"
  }]
}

```
