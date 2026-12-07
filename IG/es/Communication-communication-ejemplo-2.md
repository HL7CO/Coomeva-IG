# Comunicación clínica — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Communication: Comunicación clínica — escenario 2



## Resource Content

```json
{
  "resourceType" : "Communication",
  "id" : "communication-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/communication-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "about" : [{
    "reference" : "DetectedIssue/detected-issue-ejemplo-2"
  }],
  "sent" : "2026-12-01T10:00:00-05:00",
  "recipient" : [{
    "reference" : "Practitioner/practitioner-ejemplo-2"
  }],
  "payload" : [{
    "contentString" : "Aviso sintético de medición disponible para revisión."
  }]
}

```
