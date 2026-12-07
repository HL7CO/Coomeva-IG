# Informe de imágenes — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo DiagnosticReport: Informe de imágenes — escenario 1



## Resource Content

```json
{
  "resourceType" : "DiagnosticReport",
  "id" : "diagnostic-report-imaging-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-imaging-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/report",
    "value" : "diagnostic-report-imaging-coomeva-001"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "18748-4"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:00:00-05:00",
  "issued" : "2026-12-01T09:40:00-05:00",
  "performer" : [{
    "reference" : "Organization/organization-provider-ejemplo-1"
  }],
  "imagingStudy" : [{
    "reference" : "ImagingStudy/imaging-study-ejemplo-1"
  }],
  "conclusion" : "Informe radiológico sintético sin hallazgos agudos descritos."
}

```
