# Afiliación de red — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo OrganizationAffiliation: Afiliación de red — escenario 1



## Resource Content

```json
{
  "resourceType" : "OrganizationAffiliation",
  "id" : "organization-affiliation-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-affiliation-coomeva"]
  },
  "language" : "es-CO",
  "active" : true,
  "period" : {
    "start" : "2026-01-01",
    "end" : "2026-12-31"
  },
  "organization" : {
    "reference" : "Organization/organization-payer-ejemplo-1"
  },
  "participatingOrganization" : {
    "reference" : "Organization/organization-provider-ejemplo-1"
  },
  "code" : [{
    "coding" : [{
      "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/network-type-coomeva",
      "code" : "propia"
    }]
  }]
}

```
