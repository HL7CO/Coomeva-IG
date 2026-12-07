# Administración de medicamento — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo MedicationAdministration: Administración de medicamento — escenario 2



## Resource Content

```json
{
  "resourceType" : "MedicationAdministration",
  "id" : "medication-administration-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-administration-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "medicationReference" : {
    "reference" : "Medication/medication-ejemplo-2"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "effectiveDateTime" : "2026-12-01T10:00:00-05:00",
  "performer" : [{
    "actor" : {
      "reference" : "Practitioner/practitioner-ejemplo-2"
    }
  }],
  "request" : {
    "reference" : "MedicationRequest/medication-request-ejemplo-2"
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
