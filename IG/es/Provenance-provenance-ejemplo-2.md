# Trazabilidad y validación — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Provenance: Trazabilidad y validación — escenario 2



## Resource Content

```json
{
  "resourceType" : "Provenance",
  "id" : "provenance-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/provenance-coomeva"]
  },
  "language" : "es-CO",
  "target" : [{
    "reference" : "DiagnosticReport/diagnostic-report-ejemplo-2"
  }],
  "occurredDateTime" : "2026-12-01T10:05:00-05:00",
  "recorded" : "2026-12-01T10:10:00-05:00",
  "activity" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-DataOperation",
      "code" : "UPDATE"
    }]
  },
  "agent" : [{
    "who" : {
      "reference" : "Practitioner/practitioner-ejemplo-2"
    }
  }]
}

```
