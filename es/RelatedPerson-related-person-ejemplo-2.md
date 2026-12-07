# Persona relacionada — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo RelatedPerson: Persona relacionada — escenario 2



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "related-person-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/related-person-coomeva"]
  },
  "language" : "es-CO",
  "active" : true,
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "name" : [{
    "text" : "Cuidador ficticio 2"
  }],
  "telecom" : [{
    "system" : "email",
    "value" : "cuidador2@example.org"
  }]
}

```
