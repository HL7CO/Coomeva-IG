# ValueSet: RETHUS Qualification Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: RETHUS Qualification Codes 

 **References** 

* [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "RETHUSqualificationCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/RETHUSqualificationCodes",
  "version" : "0.1.0",
  "name" : "RETHUSqualification",
  "title" : "ValueSet: RETHUS Qualification Codes",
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
  "description" : "Conjunto de valores codificados de cualificación de las competencias de los profesionales de salud.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados se utiliza como nomenclador de cualificación de las competencias de los profesionales de salud (tomado de la versión 3 de Mipres - Sispro).",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2006+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/RETHUSqualification"
    }]
  }
}

```
