# Indicador persistente — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Flag: Indicador persistente — escenario 1



## Resource Content

```json
{
  "resourceType" : "Flag",
  "id" : "flag-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/flag-coomeva"]
  },
  "language" : "es-CO",
  "status" : "active",
  "code" : {
    "text" : "Requiere seguimiento de ejemplo"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "period" : {
    "start" : "2026-12-01"
  }
}

```
