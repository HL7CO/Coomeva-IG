# Observación clínica — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Observación clínica — escenario 1



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-coomeva-001"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "2339-0"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:10:00-05:00",
  "valueQuantity" : {
    "value" : 95,
    "system" : "http://unitsofmeasure.org",
    "code" : "mg/dL"
  }
}

```
