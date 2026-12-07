# ValueSet: CUPS Procedures - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: CUPS Procedures 

 **References** 

* [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md)
* [Estudio de imágenes - Coomeva](StructureDefinition-imaging-study-coomeva.md)
* [Procedimiento - Coomeva](StructureDefinition-procedure-coomeva.md)
* [Orden de servicio - Coomeva](StructureDefinition-service-request-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "CUPSProcedureCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/CUPSProcedureCodes",
  "version" : "0.1.0",
  "name" : "CUPSProcedureCodes",
  "title" : "ValueSet: CUPS Procedures",
  "status" : "active",
  "experimental" : false,
  "date" : "2024-07-18",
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
  "description" : "Conjunto de valores codificados colombianos de procedimientos de atención en salud.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados colombianos se utiliza para registrar procedimientos de atención en salud.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS"
    }]
  }
}

```
