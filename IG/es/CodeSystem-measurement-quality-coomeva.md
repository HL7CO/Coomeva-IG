# Calidad técnica de la medición - Coomeva - Guía de Implementación Coomeva v0.1.0

## CodeSystem: Calidad técnica de la medición - Coomeva 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Calidad técnica de la medición - Coomeva](ValueSet-measurement-quality-coomeva.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "measurement-quality-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/measurement-quality-coomeva",
  "version" : "0.1.0",
  "name" : "MeasurementQualityCoomevaCS",
  "title" : "Calidad técnica de la medición - Coomeva",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-07T08:51:37-05:00",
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
  "description" : "Catálogo propuesto para calidad técnica de la medición. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCatálogo propuesto para calidad técnica de la medición. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "aceptable",
    "display" : "Aceptable",
    "definition" : "La evaluación técnica del sistema de origen acepta la medición."
  },
  {
    "code" : "cuestionable",
    "display" : "Cuestionable",
    "definition" : "La evaluación técnica identifica limitaciones; consultar el motivo."
  },
  {
    "code" : "rechazada",
    "display" : "Rechazada",
    "definition" : "La medición no supera los controles técnicos del origen."
  },
  {
    "code" : "no-evaluada",
    "display" : "No evaluada",
    "definition" : "No se ha efectuado evaluación técnica de calidad."
  }]
}

```
