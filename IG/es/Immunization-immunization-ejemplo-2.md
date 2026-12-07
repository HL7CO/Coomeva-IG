# Inmunización — no realizada - Guía de Implementación Coomeva v0.1.0

## Ejemplo Immunization: Inmunización — no realizada



## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "immunization-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/immunization",
    "value" : "SYN-002"
  }],
  "status" : "not-done",
  "statusReason" : {
    "text" : "Aplicación aplazada a solicitud del paciente ficticio."
  },
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "871751006"
    }]
  },
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "occurrenceDateTime" : "2026-12-01T09:30:00-05:00"
}

```
