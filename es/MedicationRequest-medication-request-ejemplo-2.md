# Prescripción — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo MedicationRequest: Prescripción — escenario 2



## Resource Content

```json
{
  "resourceType" : "MedicationRequest",
  "id" : "medication-request-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/prescription",
    "value" : "SYN-002"
  }],
  "status" : "on-hold",
  "intent" : "order",
  "medicationReference" : {
    "reference" : "Medication/medication-ejemplo-2"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "authoredOn" : "2026-12-01T09:30:00-05:00",
  "requester" : {
    "reference" : "PractitionerRole/practitioner-role-ejemplo-2"
  },
  "dosageInstruction" : [{
    "text" : "Pauta ilustrativa; consultar la orden clínica completa."
  }]
}

```
