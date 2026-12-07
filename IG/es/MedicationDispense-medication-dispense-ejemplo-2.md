# Dispensación — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo MedicationDispense: Dispensación — escenario 2



## Resource Content

```json
{
  "resourceType" : "MedicationDispense",
  "id" : "medication-dispense-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "medicationReference" : {
    "reference" : "Medication/medication-ejemplo-2"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "authorizingPrescription" : [{
    "reference" : "MedicationRequest/medication-request-ejemplo-2"
  }],
  "quantity" : {
    "value" : 10,
    "unit" : "unidad de presentación",
    "system" : "http://unitsofmeasure.org",
    "code" : "1"
  },
  "whenHandedOver" : "2026-12-02T10:00:00-05:00"
}

```
