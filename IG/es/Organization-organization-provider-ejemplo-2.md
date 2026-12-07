# Organización prestadora — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Organization: Organización prestadora — escenario 2



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "organization-provider-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-IPS-002"
  },
  {
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/DIAN",
    "value" : "SYN-NIT-002"
  },
  {
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/REPS",
    "value" : "SYN-REPS-002"
  }],
  "active" : true,
  "name" : "IPS Ejemplo 2"
}

```
