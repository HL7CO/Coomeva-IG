# Resultado de laboratorio — resultado ausente - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Resultado de laboratorio — resultado ausente



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-laboratory-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-laboratory-coomeva-002"
  }],
  "basedOn" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-2"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "2339-0"
    }],
    "text" : "Glucosa en sangre"
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "effectiveDateTime" : "2026-12-01T09:20:00-05:00",
  "issued" : "2026-12-01T09:30:00-05:00",
  "performer" : [{
    "reference" : "Organization/organization-provider-ejemplo-2"
  }],
  "dataAbsentReason" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/data-absent-reason",
      "code" : "error"
    }]
  },
  "specimen" : {
    "reference" : "Specimen/specimen-ejemplo-2"
  }
}

```
