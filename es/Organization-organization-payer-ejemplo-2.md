# Organización pagadora — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Organization: Organización pagadora — escenario 2



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "organization-payer-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-PAGADOR-002"
  }],
  "active" : true,
  "type" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/organization-type",
      "code" : "ins"
    }]
  }],
  "name" : "Pagador de prueba 2"
}

```
