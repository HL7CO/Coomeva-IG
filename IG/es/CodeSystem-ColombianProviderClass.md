# CodeSystem: Colombian Provider Class - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Provider Class 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Provider Class](ValueSet-ColombianProviderClassCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianProviderClass",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianProviderClass",
  "version" : "0.1.0",
  "name" : "ColombianProviderClass",
  "title" : "CodeSystem: Colombian Provider Class",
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
  "description" : "Sistema de codificación de clases de organizaciones prestadoras de salud en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de tipos de organizaciones prestadoras de servicios de salud en Colombia, según la información registrada en el REPS.",
  "copyright" : "HL7 Colombia, CC-BY-4.0 2023+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "IPS",
    "display" : "Institución Prestadora de Servicios de Salud"
  },
  {
    "code" : "TEP",
    "display" : "Transporte Especial de Pacientes"
  },
  {
    "code" : "OTHER",
    "display" : "Objeto social diferente a la prestación de servicios de salud"
  },
  {
    "code" : "GFA",
    "display" : "Gestor Farmacéutico"
  },
  {
    "code" : "IND",
    "display" : "Profesional Independiente"
  }]
}

```
