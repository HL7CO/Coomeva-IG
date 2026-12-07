# Plan individual de atención — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo CarePlan: Plan individual de atención — escenario 1



## Resource Content

```json
{
  "resourceType" : "CarePlan",
  "id" : "care-plan-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/care-plan-coomeva"]
  },
  "language" : "es-CO",
  "status" : "active",
  "intent" : "plan",
  "title" : "Plan individual sintético",
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "period" : {
    "start" : "2026-12-01"
  }
}

```
