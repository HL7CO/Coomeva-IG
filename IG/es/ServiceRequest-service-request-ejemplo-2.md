# Orden de servicio — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo ServiceRequest: Orden de servicio — escenario 2



## Resource Content

```json
{
  "resourceType" : "ServiceRequest",
  "id" : "service-request-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/order",
    "value" : "SYN-002"
  }],
  "status" : "active",
  "intent" : "order",
  "category" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "108252007"
    }]
  }],
  "priority" : "routine",
  "code" : {
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS",
      "code" : "903841"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "authoredOn" : "2026-12-01T08:30:00-05:00",
  "requester" : {
    "reference" : "PractitionerRole/practitioner-role-ejemplo-2"
  }
}

```
