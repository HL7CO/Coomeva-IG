# Antecedente familiar — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo FamilyMemberHistory: Antecedente familiar — escenario 1



## Resource Content

```json
{
  "resourceType" : "FamilyMemberHistory",
  "id" : "family-member-history-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/family-member-history-coomeva"]
  },
  "language" : "es-CO",
  "status" : "completed",
  "patient" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "date" : "2026-12-01",
  "relationship" : {
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ParentescoAntecedente",
      "code" : "01"
    }]
  },
  "condition" : [{
    "code" : {
      "coding" : [{
        "system" : "http://hl7.org/fhir/sid/icd-10",
        "code" : "I10"
      }]
    }
  }]
}

```
