# Clasificación de triage — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Clasificación de triage — escenario 1



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-triage-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-triage-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-triage-coomeva-001"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "225390008"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "encounter" : {
    "reference" : "Encounter/encounter-emergency-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:10:00-05:00",
  "valueCodeableConcept" : {
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ClaseTriage",
      "code" : "03"
    }]
  }
}

```
