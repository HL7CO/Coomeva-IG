# Encuentro ambulatorio — finalizado - Guía de Implementación Coomeva v0.1.0

## Ejemplo Encounter: Encuentro ambulatorio — finalizado



## Resource Content

```json
{
  "resourceType" : "Encounter",
  "id" : "encounter-ambulatory-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-ambulatory-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/encounter",
    "value" : "encounter-ambulatory-coomeva-001"
  }],
  "status" : "finished",
  "class" : {
    "system" : "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code" : "AMB"
  },
  "type" : [{
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality",
      "code" : "01"
    }]
  }],
  "subject" : {
    "reference" : "Patient/patient-ejemplo-1"
  },
  "participant" : [{
    "type" : [{
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
        "code" : "ATND"
      }]
    }],
    "individual" : {
      "reference" : "PractitionerRole/practitioner-role-ejemplo-1"
    }
  }],
  "period" : {
    "start" : "2026-12-01T08:00:00-05:00",
    "end" : "2026-12-01T10:00:00-05:00"
  },
  "location" : [{
    "location" : {
      "reference" : "Location/location-ejemplo-1"
    }
  }],
  "serviceProvider" : {
    "reference" : "Organization/organization-provider-ejemplo-1"
  }
}

```
