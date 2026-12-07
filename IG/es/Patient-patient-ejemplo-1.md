# Paciente — identidad sintética 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Patient: Paciente — identidad sintética 1



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "patient-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientNationality",
    "valueCoding" : {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ISO31661",
      "code" : "170",
      "display" : "Colombia"
    }
  },
  {
    "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionBiologicalGender",
    "valueCoding" : {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianGenderGroup",
      "code" : "02",
      "display" : "Mujer"
    }
  },
  {
    "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientGenderIdentity",
    "valueCoding" : {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianGenderIdentity",
      "code" : "02",
      "display" : "Femenino"
    }
  },
  {
    "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientDisability",
    "valueCoding" : {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianDisabilityClassification",
      "code" : "08",
      "display" : "Sin discapacidad"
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
    "value" : "SYN-DOC-Patient-001"
  },
  {
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/patient",
    "value" : "SYN-Patient-001"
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
  "telecom" : [{
    "extension" : [{
      "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contact-channel-coomeva",
      "valueCode" : "correo"
    }],
    "system" : "email",
    "value" : "persona1@example.org",
    "rank" : 1
  }],
  "gender" : "female",
  "birthDate" : "1980-06-15",
  "deceasedBoolean" : false,
  "address" : [{
    "extension" : [{
      "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionResidenceZone",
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
