# Profesional — identidad sintética 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Practitioner: Profesional — identidad sintética 1



## Resource Content

```json
{
  "resourceType" : "Practitioner",
  "id" : "practitioner-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva",
    "valueCoding" : {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ISO31661",
      "code" : "170",
      "display" : "Colombia"
    }
  }],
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
    "value" : "SYN-DOC-Practitioner-001"
  },
  {
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/practitioner",
    "value" : "SYN-Practitioner-001"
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
    "given" : ["Ana"]
  }],
  "address" : [{
    "extension" : [{
      "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva",
      "valueCoding" : {
        "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianResidenceZone",
        "code" : "01",
        "display" : "Urbana"
      }
    }],
    "use" : "home",
    "city" : "Cali",
    "_city" : {
      "extension" : [{
        "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality",
        "valueCoding" : {
          "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/DIVIPOLA",
          "code" : "76001"
        }
      }]
    },
    "state" : "Valle del Cauca",
    "_state" : {
      "extension" : [{
        "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment",
        "valueCoding" : {
          "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/DIVIPOLA",
          "code" : "76"
        }
      }]
    },
    "country" : "CO",
    "_country" : {
      "extension" : [{
        "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode",
        "valueCoding" : {
          "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ISO31661",
          "code" : "170"
        }
      }]
    }
  }]
}

```
