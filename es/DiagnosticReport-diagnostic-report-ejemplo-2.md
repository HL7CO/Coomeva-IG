# Informe diagnóstico — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo DiagnosticReport: Informe diagnóstico — escenario 2



## Resource Content

```json
{
  "resourceType" : "DiagnosticReport",
  "id" : "diagnostic-report-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/report",
    "value" : "diagnostic-report-coomeva-002"
  }],
  "basedOn" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-2"
  }],
  "status" : "preliminary",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "11502-2"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "effectiveDateTime" : "2026-12-01T09:00:00-05:00",
  "issued" : "2026-12-01T09:40:00-05:00",
  "performer" : [{
    "reference" : "Organization/organization-provider-ejemplo-2"
  }],
  "result" : [{
    "reference" : "Observation/observation-laboratory-ejemplo-2"
  }]
}

```
