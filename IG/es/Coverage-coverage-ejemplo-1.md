# Cobertura — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Coverage: Cobertura — escenario 1



## Resource Content

```json
{
  "resourceType" : "Coverage",
  "id" : "coverage-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/coverage",
    "value" : "SYN-001"
  }],
  "status" : "active",
  "beneficiary" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "relationship" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/subscriber-relationship",
      "code" : "self"
    }]
  },
  "period" : {
    "start" : "2026-01-01",
    "end" : "2026-12-31"
  },
  "payor" : [{
    "reference" : "Organization/organization-payer-ejemplo-1"
  }]
}

```
