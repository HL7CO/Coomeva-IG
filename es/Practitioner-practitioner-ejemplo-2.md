# Profesional — identidad sintética 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Practitioner: Profesional — identidad sintética 2



## Resource Content

```json
{
  "resourceType" : "Practitioner",
  "id" : "practitioner-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianPersonIdentifier",
        "code" : "CC"
      },
      {
        "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code" : "PN"
      }]
    },
    "system" : "https://fhir.minsalud.gov.co/rda/NamingSystem/RNEC",
    "value" : "SYN-DOC-Practitioner-002"
  },
  {
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/practitioner",
    "value" : "SYN-Practitioner-002"
  }],
  "active" : true,
  "name" : [{
    "use" : "official",
    "family" : "Ejemplo Prueba",
    "_family" : {
      "extension" : [{
        "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName",
        "valueString" : "Ejemplo"
      },
      {
        "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName",
        "valueString" : "Prueba"
      }]
    },
    "given" : ["Carlos"]
  }]
}

```
