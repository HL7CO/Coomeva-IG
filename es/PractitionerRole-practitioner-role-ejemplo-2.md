# Rol del profesional — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo PractitionerRole: Rol del profesional — escenario 2



## Resource Content

```json
{
  "resourceType" : "PractitionerRole",
  "id" : "practitioner-role-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
  },
  "language" : "es-CO",
  "active" : true,
  "period" : {
    "start" : "2026-01-01"
  },
  "practitioner" : {
    "reference" : "Practitioner/practitioner-ejemplo-2"
  },
  "organization" : {
    "reference" : "Organization/organization-provider-ejemplo-2"
  },
  "specialty" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "408443003"
    }]
  }],
  "location" : [{
    "reference" : "Location/location-ejemplo-2"
  }],
  "healthcareService" : [{
    "reference" : "HealthcareService/healthcare-service-ejemplo-2"
  }]
}

```
