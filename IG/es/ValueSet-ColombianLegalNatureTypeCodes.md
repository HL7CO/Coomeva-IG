# ValueSet: Colombian Legal Nature Type - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Colombian Legal Nature Type 

 **References** 

* [Organización prestadora - Coomeva](StructureDefinition-organization-provider-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianLegalNatureTypeCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianLegalNatureTypeCodes",
  "version" : "0.1.0",
  "name" : "ColombianLegalNatureType",
  "title" : "ValueSet: Colombian Legal Nature Type",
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
  "description" : "Conjunto de valores codificados de naturaleza jurídica de organizaciones en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados se utiliza para registrar el tipo de naturaleza jurídica de organizaciones en Colombia (privada, pública, empresa social del estado, mixta), según la información registrada en el REPS.",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianLegalNatureType"
    }]
  }
}

```
