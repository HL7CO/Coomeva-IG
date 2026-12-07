# Hábitos y estilo de vida — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Hábitos y estilo de vida — escenario 1



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-lifestyle-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-lifestyle-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-lifestyle-coomeva-001"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "72166-2"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:10:00-05:00",
  "valueCodeableConcept" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "266919005"
    }]
  }
}

```
