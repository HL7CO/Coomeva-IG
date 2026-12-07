# ValueSet: Colombian Gender Identity Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Colombian Gender Identity Codes 

 **References** 

* [Extension: GenderIdentity](StructureDefinition-ExtensionPatientGenderIdentity.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianGenderIdentityCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianGenderIdentityCodes",
  "version" : "0.1.0",
  "name" : "ColombianGenderIdentityCodes",
  "title" : "ValueSet: Colombian Gender Identity Codes",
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
  "description" : "Conjunto de valores codificados de identidad de género en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores de identidad de género de personas en Colombia, se utiliza en *Extensiones FHIR* asociadas con el recurso *Patient*.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianGenderIdentity"
    }]
  }
}

```
