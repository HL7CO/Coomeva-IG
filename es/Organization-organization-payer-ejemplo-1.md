# Organización pagadora — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Organization: Organización pagadora — escenario 1



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "organization-payer-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-PAGADOR-001"
  }],
  "active" : true,
  "type" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/organization-type",
      "code" : "ins"
    }]
  }],
  "name" : "Pagador de prueba 1"
}

```
