# Alergia e intolerancia — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo AllergyIntolerance: Alergia e intolerancia — escenario 2



## Resource Content

```json
{
  "resourceType" : "AllergyIntolerance",
  "id" : "allergy-intolerance-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/allergy-intolerance-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/allergy",
    "value" : "SYN-002"
  }],
  "clinicalStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/allergyintolerance-clinical",
      "code" : "active"
    }]
  },
  "verificationStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/allergyintolerance-verification",
      "code" : "unconfirmed"
    }]
  },
  "type" : "allergy",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "91936005"
    }],
    "text" : "Alergia a penicilina en ejemplo sintético"
  },
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "recordedDate" : "2026-12-01",
  "reaction" : [{
    "manifestation" : [{
      "coding" : [{
        "system" : "http://snomed.info/sct",
        "code" : "247472004"
      }]
    }],
    "severity" : "mild"
  }]
}

```
