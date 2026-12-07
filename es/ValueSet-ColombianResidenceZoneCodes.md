# ValueSet: Colombian Residence Zone Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Colombian Residence Zone Codes 

 **References** 

* [Extension: ResidenceZone](StructureDefinition-ExtensionResidenceZone.md)
* [Zona territorial de la dirección - Coomeva](StructureDefinition-address-zone-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianResidenceZoneCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianResidenceZoneCodes",
  "version" : "0.1.0",
  "name" : "ColombianResidenceZoneCodes",
  "title" : "ValueSet: Colombian Residence Zone Codes",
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
  "description" : "Conjunto de valores codificados de zona de residencia en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores de zona de residencia en Colombia, se utiliza en las *Extensiones FHIR* asociadas con el tipo de dato *Address*.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianResidenceZone"
    }]
  }
}

```
