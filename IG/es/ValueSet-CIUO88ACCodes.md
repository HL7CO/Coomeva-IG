# ValueSet: CIUO88AC Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: CIUO88AC Codes 

 **References** 

* [Ocupación del paciente - Coomeva](StructureDefinition-observation-occupation-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "CIUO88ACCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/CIUO88ACCodes",
  "version" : "0.1.0",
  "name" : "CIUO88AC",
  "title" : "ValueSet: CIUO88AC Codes",
  "status" : "active",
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
  "description" : "Conjunto de valores codificados según la Clasificación Internacional Uniforme de Ocupaciones Adaptada para Colombia (CIUO-88 A.C.).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores de la Clasificación Internacional Uniforme de Ocupaciones (CIUO-88), se utiliza para el registro observaciones (FHIR Observation), de la ocupación del paciente en el momento de la atención o para el registro de información de profesionales (FHIR Practitioner).",
  "copyright" : "DANE, CC-BY-4.0 2005+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CIUO88AC"
    }]
  }
}

```
