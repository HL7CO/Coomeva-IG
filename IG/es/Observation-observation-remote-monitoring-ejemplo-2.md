# Monitoreo remoto — presión arterial - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Monitoreo remoto — presión arterial



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-remote-monitoring-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva",
    "valueCodeableConcept" : {
      "coding" : [{
        "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/measurement-quality-coomeva",
        "code" : "aceptable"
      }]
    }
  }],
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-remote-monitoring-coomeva-002"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "85354-9"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "effectiveDateTime" : "2026-12-01T09:20:00-05:00",
  "device" : {
    "reference" : "Device/device-ejemplo-2"
  },
  "component" : [{
    "code" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "8480-6"
      }]
    },
    "valueQuantity" : {
      "value" : 128,
      "system" : "http://unitsofmeasure.org",
      "code" : "mm[Hg]"
    }
  },
  {
    "code" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "8462-4"
      }]
    },
    "valueQuantity" : {
      "value" : 82,
      "system" : "http://unitsofmeasure.org",
      "code" : "mm[Hg]"
    }
  }]
}

```
