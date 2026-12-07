# CodeSystem: Grupo de Servicios - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Grupo de Servicios 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Grupo de Servicios](ValueSet-GrupoServiciosCodigos.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "GrupoServicios",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/GrupoServicios",
  "version" : "0.1.0",
  "name" : "GrupoServicios",
  "title" : "CodeSystem: Grupo de Servicios",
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
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "01",
    "display" : "Consulta externa"
  },
  {
    "code" : "02",
    "display" : "Apoyo diagnóstico y complementación terapéutica"
  },
  {
    "code" : "03",
    "display" : "Internación"
  },
  {
    "code" : "04",
    "display" : "Quirúrgico"
  },
  {
    "code" : "05",
    "display" : "Atención inmediata"
  }]
}

```
