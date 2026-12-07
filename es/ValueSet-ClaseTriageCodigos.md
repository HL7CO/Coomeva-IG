# ValueSet: Clasificación de Triage. - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Clasificación de Triage. 

 **References** 

* [Clasificación de triage - Coomeva](StructureDefinition-observation-triage-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ClaseTriageCodigos",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ClaseTriageCodigos",
  "version" : "0.1.0",
  "name" : "ClaseTriageCodigos",
  "title" : "ValueSet: Clasificación de Triage.",
  "status" : "active",
  "experimental" : false,
  "date" : "2021-09-21",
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
  "description" : "Código de clasificación del Triage para un encuentro de urgencias en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de clasificación de Triage para encuentros de atención en urgencias en Colombia.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2024+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ClaseTriage"
    }]
  }
}

```
