# ValueSet: Mipres Dosage Route - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Mipres Dosage Route 

 **References** 

* [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "VADCodigos",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/VADCodigos",
  "version" : "0.1.0",
  "name" : "VADCodigos",
  "title" : "ValueSet: Mipres Dosage Route",
  "status" : "active",
  "experimental" : false,
  "date" : "2023-07-30",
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
  "description" : "Value Set for route of administration of a medication rug dose .\r\n\r\n[ES: Conjunto de valores codificados de vía de administración de medicamento.]",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados se utiliza como nomenclador de vía de administración de dosis de un medicamento.",
  "copyright" : "SISPRO, CCBY4.0 2006+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/VAD"
    }]
  }
}

```
