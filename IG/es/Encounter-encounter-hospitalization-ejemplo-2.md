# Encuentro hospitalario — en curso - Guía de Implementación Coomeva v0.1.0

## Ejemplo Encounter: Encuentro hospitalario — en curso



## Resource Content

```json
{
  "resourceType" : "Encounter",
  "id" : "encounter-hospitalization-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-hospitalization-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/encounter",
    "value" : "encounter-hospitalization-coomeva-002"
  }],
  "status" : "in-progress",
  "class" : {
    "system" : "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code" : "IMP"
  },
  "type" : [{
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality",
      "code" : "01"
    }]
  }],
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "participant" : [{
    "type" : [{
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
        "code" : "ATND"
      }]
    }],
    "individual" : {
      "reference" : "PractitionerRole/practitioner-role-ejemplo-2"
    }
  }],
  "period" : {
    "start" : "2026-12-01T08:00:00-05:00"
  },
  "location" : [{
    "location" : {
      "reference" : "Location/location-ejemplo-2"
    }
  }],
  "serviceProvider" : {
    "reference" : "Organization/organization-provider-ejemplo-2"
  }
}

```
