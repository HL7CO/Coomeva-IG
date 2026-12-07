# Solicitud de autorización financiera — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Claim: Solicitud de autorización financiera — escenario 2



## Resource Content

```json
{
  "resourceType" : "Claim",
  "id" : "claim-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/claim-coomeva"]
  },
  "language" : "es-CO",
  "status" : "active",
  "type" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/claim-type",
      "code" : "professional"
    }]
  },
  "use" : "preauthorization",
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "created" : "2026-12-01",
  "provider" : {
    "reference" : "Organization/organization-provider-ejemplo-2"
  },
  "priority" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/processpriority",
      "code" : "normal"
    }]
  },
  "insurance" : [{
    "sequence" : 1,
    "focal" : true,
    "coverage" : {
      "reference" : "Coverage/coverage-ejemplo-2"
    }
  }]
}

```
