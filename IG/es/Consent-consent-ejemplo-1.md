# Consentimiento — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Consent: Consentimiento — escenario 1



## Resource Content

```json
{
  "resourceType" : "Consent",
  "id" : "consent-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/consent-coomeva"]
  },
  "language" : "es-CO",
  "status" : "active",
  "scope" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/consentscope",
      "code" : "patient-privacy"
    }]
  },
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/consentcategorycodes",
      "code" : "research"
    }]
  }],
  "patient" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "dateTime" : "2026-12-01T08:00:00-05:00",
  "policyRule" : {
    "text" : "Política sintética de uso de datos en investigación de ejemplo"
  },
  "provision" : {
    "type" : "permit"
  }
}

```
