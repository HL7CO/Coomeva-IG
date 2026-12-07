# Prescripción — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo MedicationRequest: Prescripción — escenario 1



## Resource Content

```json
{
  "resourceType" : "MedicationRequest",
  "id" : "medication-request-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/prescription",
    "value" : "SYN-001"
  }],
  "status" : "active",
  "intent" : "order",
  "medicationReference" : {
    "reference" : "Medication/medication-ejemplo-1"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "authoredOn" : "2026-12-01T09:30:00-05:00",
  "requester" : {
    "reference" : "PractitionerRole/practitioner-role-ejemplo-1"
  },
  "dosageInstruction" : [{
    "text" : "Pauta ilustrativa; consultar la orden clínica completa."
  }]
}

```
