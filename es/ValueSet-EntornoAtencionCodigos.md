# ValueSet: Entorno donde se realiza la atención - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Entorno donde se realiza la atención 

 **References** 

* [Entorno de atención ofertado - Coomeva](StructureDefinition-service-setting-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "EntornoAtencionCodigos",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/EntornoAtencionCodigos",
  "version" : "0.1.0",
  "name" : "EntornoAtencionCodigos",
  "title" : "ValueSet: Entorno donde se realiza la atención",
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
  "description" : "Conjunto de códigos de entorno donde se realiza la atención",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador entorno donde se realiza la atención",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/EntornoAtencion"
    }]
  }
}

```
