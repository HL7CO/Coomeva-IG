# Espécimen — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Specimen: Espécimen — escenario 1



## Resource Content

```json
{
  "resourceType" : "Specimen",
  "id" : "specimen-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva"]
  },
  "language" : "es-CO",
  "status" : "available",
  "type" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "119364003"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "request" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-1"
  }],
  "collection" : {
    "collectedDateTime" : "2026-12-01T08:45:00-05:00"
  }
}

```
