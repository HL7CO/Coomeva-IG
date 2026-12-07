# Organización prestadora — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Organization: Organización prestadora — escenario 1



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "organization-provider-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-IPS-001"
  },
  {
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/DIAN",
    "value" : "SYN-NIT-001"
  },
  {
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/REPS",
    "value" : "SYN-REPS-001"
  }],
  "active" : true,
  "name" : "IPS Ejemplo 1"
}

```
