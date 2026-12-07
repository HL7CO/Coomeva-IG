# Rol del profesional — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo PractitionerRole: Rol del profesional — escenario 1



## Resource Content

```json
{
  "resourceType" : "PractitionerRole",
  "id" : "practitioner-role-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
  },
  "language" : "es-CO",
  "active" : true,
  "period" : {
    "start" : "2026-01-01"
  },
  "practitioner" : {
    "reference" : "Practitioner/practitioner-ejemplo-1"
  },
  "organization" : {
    "reference" : "Organization/organization-provider-ejemplo-1"
  },
  "specialty" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "408443003"
    }]
  }],
  "location" : [{
    "reference" : "Location/location-ejemplo-1"
  }],
  "healthcareService" : [{
    "reference" : "HealthcareService/healthcare-service-ejemplo-1"
  }]
}

```
