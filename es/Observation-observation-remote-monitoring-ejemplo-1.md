# Monitoreo remoto — frecuencia cardiaca - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Monitoreo remoto — frecuencia cardiaca



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-remote-monitoring-ejemplo-1",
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
    "value" : "observation-remote-monitoring-coomeva-001"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "8867-4"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:10:00-05:00",
  "valueQuantity" : {
    "value" : 78,
    "system" : "http://unitsofmeasure.org",
    "code" : "/min"
  },
  "device" : {
    "reference" : "Device/device-ejemplo-1"
  }
}

```
