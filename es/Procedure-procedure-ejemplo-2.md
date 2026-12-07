# Procedimiento — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Procedure: Procedimiento — escenario 2



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "procedure-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"]
  },
  "language" : "es-CO",
  "basedOn" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-2"
  }],
  "status" : "completed",
  "code" : {
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS",
      "code" : "903841"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "encounter" : {
    "reference" : "Encounter/encounter-ejemplo-2"
  },
  "performedDateTime" : "2026-12-01T09:00:00-05:00",
  "performer" : [{
    "actor" : {
      "reference" : "Practitioner/practitioner-ejemplo-2"
    }
  }]
}

```
