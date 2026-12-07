# Revisión clínica de resultado — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Task: Revisión clínica de resultado — escenario 2



## Resource Content

```json
{
  "resourceType" : "Task",
  "id" : "task-result-review-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva"]
  },
  "language" : "es-CO",
  "status" : "in-progress",
  "intent" : "order",
  "focus" : {
    "reference" : "DiagnosticReport/diagnostic-report-ejemplo-2"
  },
  "for" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "executionPeriod" : {
    "start" : "2026-12-01T10:00:00-05:00"
  },
  "owner" : {
    "reference" : "Practitioner/practitioner-ejemplo-2"
  }
}

```
