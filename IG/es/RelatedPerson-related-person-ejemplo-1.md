# Persona relacionada — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo RelatedPerson: Persona relacionada — escenario 1



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "related-person-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/related-person-coomeva"]
  },
  "language" : "es-CO",
  "active" : true,
  "patient" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "name" : [{
    "text" : "Cuidador ficticio 1"
  }],
  "telecom" : [{
    "system" : "email",
    "value" : "cuidador1@example.org"
  }]
}

```
