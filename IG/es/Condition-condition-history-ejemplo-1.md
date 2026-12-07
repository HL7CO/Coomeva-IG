# Antecedente patológico — confirmado - Guía de Implementación Coomeva v0.1.0

## Ejemplo Condition: Antecedente patológico — confirmado



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "condition-history-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-history-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/condition",
    "value" : "condition-history-coomeva-001"
  }],
  "clinicalStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
      "code" : "active"
    }]
  },
  "verificationStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-ver-status",
      "code" : "confirmed"
    }]
  },
  "code" : {
    "coding" : [{
      "system" : "http://hl7.org/fhir/sid/icd-10",
      "code" : "I10"
    }],
    "text" : "Hipertensión esencial documentada en ejemplo sintético"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "recordedDate" : "2026-12-01"
}

```
