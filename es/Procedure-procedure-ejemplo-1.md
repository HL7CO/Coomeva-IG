# Procedimiento — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Procedure: Procedimiento — escenario 1



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "procedure-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"]
  },
  "language" : "es-CO",
  "basedOn" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-1"
  }],
  "status" : "completed",
  "code" : {
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS",
      "code" : "903841"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "encounter" : {
    "reference" : "Encounter/encounter-ejemplo-1"
  },
  "performedDateTime" : "2026-12-01T09:00:00-05:00",
  "performer" : [{
    "actor" : {
      "reference" : "Practitioner/practitioner-ejemplo-1"
    }
  }]
}

```
