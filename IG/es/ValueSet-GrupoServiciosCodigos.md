# ValueSet: Grupo de Servicios - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Grupo de Servicios 

 **References** 

* [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "GrupoServiciosCodigos",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/GrupoServiciosCodigos",
  "version" : "0.1.0",
  "name" : "GrupoServiciosCodigos",
  "title" : "ValueSet: Grupo de Servicios",
  "status" : "active",
  "experimental" : false,
  "date" : "2022-06-16",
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
  "description" : "Sistema de codificación de grupo de servicio o ámbito de prescripción o administración de una tecnología en salud.]",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de grupo de servicio o ámbito de prescripción o administración de una tecnología en salud.]",
  "copyright" : "SISPRO, CCBY4.0 2022+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/GrupoServicios"
    }]
  }
}

```
