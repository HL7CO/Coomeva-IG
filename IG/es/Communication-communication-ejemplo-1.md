# Comunicación clínica — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Communication: Comunicación clínica — escenario 1



## Resource Content

```json
{
  "resourceType" : "Communication",
  "id" : "communication-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/communication-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "about" : [{
    "reference" : "DetectedIssue/detected-issue-ejemplo-1"
  }],
  "sent" : "2026-12-01T10:00:00-05:00",
  "recipient" : [{
    "reference" : "Practitioner/practitioner-ejemplo-1"
  }],
  "payload" : [{
    "contentString" : "Aviso sintético de medición disponible para revisión."
  }]
}

```
