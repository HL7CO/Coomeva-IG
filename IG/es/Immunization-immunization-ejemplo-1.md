# Inmunización — aplicada - Guía de Implementación Coomeva v0.1.0

## Ejemplo Immunization: Inmunización — aplicada



## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "immunization-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/immunization",
    "value" : "SYN-001"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "871751006"
    }]
  },
  "patient" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "occurrenceDateTime" : "2026-12-01T09:30:00-05:00",
  "lotNumber" : "LOTE-SINTETICO",
  "protocolApplied" : [{
    "doseNumberPositiveInt" : 1
  }]
}

```
