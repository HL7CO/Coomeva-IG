# Resultado de laboratorio — resultado cuantitativo - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Resultado de laboratorio — resultado cuantitativo



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-laboratory-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-laboratory-coomeva-001"
  }],
  "basedOn" : [{
    "reference" : "ServiceRequest/service-request-ejemplo-1"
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
    "reference" : "Patient/patient-ejemplo-1"
  },
  "effectiveDateTime" : "2026-12-01T09:10:00-05:00",
  "issued" : "2026-12-01T09:30:00-05:00",
  "performer" : [{
    "reference" : "Organization/organization-provider-ejemplo-1"
  }],
  "valueQuantity" : {
    "value" : 95,
    "system" : "http://unitsofmeasure.org",
    "code" : "mg/dL"
  },
  "specimen" : {
    "reference" : "Specimen/specimen-ejemplo-1"
  },
  "referenceRange" : [{
    "low" : {
      "value" : 70,
      "system" : "http://unitsofmeasure.org",
      "code" : "mg/dL"
    },
    "high" : {
      "value" : 100,
      "system" : "http://unitsofmeasure.org",
      "code" : "mg/dL"
    }
  }]
}

```
