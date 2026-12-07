# Administración de medicamento — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo MedicationAdministration: Administración de medicamento — escenario 1



## Resource Content

```json
{
  "resourceType" : "MedicationAdministration",
  "id" : "medication-administration-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-administration-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "medicationReference" : {
    "reference" : "Medication/medication-ejemplo-1"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T10:00:00-05:00",
  "performer" : [{
    "actor" : {
      "reference" : "Practitioner/practitioner-ejemplo-1"
    }
  }],
  "request" : {
    "reference" : "MedicationRequest/medication-request-ejemplo-1"
  },
  "dosage" : {
    "text" : "Administración sintética; dosis en registro clínico de prueba.",
    "dose" : {
      "value" : 800,
      "system" : "http://unitsofmeasure.org",
      "code" : "mg"
    }
  }
}

```
