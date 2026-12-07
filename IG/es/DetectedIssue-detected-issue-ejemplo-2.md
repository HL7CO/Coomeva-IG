# Alerta clínica — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo DetectedIssue: Alerta clínica — escenario 2



## Resource Content

```json
{
  "resourceType" : "DetectedIssue",
  "id" : "detected-issue-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/detected-issue-coomeva"]
  },
  "language" : "es-CO",
  "status" : "preliminary",
  "code" : {
    "text" : "Revisión de medición solicitada por regla de ejemplo"
  },
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "identifiedDateTime" : "2026-12-01T09:40:00-05:00",
  "evidence" : [{
    "detail" : [{
      "reference" : "Observation/observation-remote-monitoring-ejemplo-2"
    }]
  }],
  "detail" : "Evento sintético creado para mostrar trazabilidad; no deriva automáticamente de normalidad o anormalidad."
}

```
