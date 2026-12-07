# Paciente — identidad sintética 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Patient: Paciente — identidad sintética 2



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "patient-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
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
    "value" : "SYN-DOC-Patient-002"
  },
  {
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/patient",
    "value" : "SYN-Patient-002"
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
  }],
  "telecom" : [{
    "extension" : [{
      "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contact-channel-coomeva",
      "valueCode" : "correo"
    }],
    "system" : "email",
    "value" : "persona2@example.org",
    "rank" : 1
  }],
  "gender" : "male",
  "birthDate" : "1980-06-15",
  "deceasedBoolean" : false
}

```
