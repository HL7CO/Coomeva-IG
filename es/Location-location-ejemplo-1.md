# Sede — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Location: Sede — escenario 1



## Resource Content

```json
{
  "resourceType" : "Location",
  "id" : "location-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-operation-period-coomeva",
    "valuePeriod" : {
      "start" : "2026-01-01"
    }
  }],
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/location",
    "value" : "SYN-SEDE-001"
  },
  {
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/REPS",
    "value" : "SYN-REPS-SEDE-001"
  }],
  "status" : "active",
  "name" : "Sede de ejemplo 1",
  "mode" : "instance",
  "physicalType" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/location-physical-type",
      "code" : "bu"
    }]
  },
  "managingOrganization" : {
    "reference" : "Organization/organization-provider-ejemplo-1"
  },
  "hoursOfOperation" : [{
    "daysOfWeek" : ["mon"],
    "openingTime" : "08:00:00",
    "closingTime" : "17:00:00"
  }]
}

```
