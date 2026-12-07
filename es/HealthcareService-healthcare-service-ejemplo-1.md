# Oferta de servicios — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo HealthcareService: Oferta de servicios — escenario 1



## Resource Content

```json
{
  "resourceType" : "HealthcareService",
  "id" : "healthcare-service-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva",
    "valueCodeableConcept" : {
      "coding" : [{
        "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality",
        "code" : "01"
      }]
    }
  },
  {
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva",
    "valueCodeableConcept" : {
      "coding" : [{
        "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/service-complexity-coomeva",
        "code" : "baja"
      }]
    }
  },
  {
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva",
    "valueBoolean" : false
  },
  {
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-authorization-coomeva",
    "valueBoolean" : true
  }],
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/healthcare-service",
    "value" : "SYN-SERVICIO-001"
  }],
  "active" : true,
  "providedBy" : {
    "reference" : "Organization/organization-provider-ejemplo-1"
  },
  "type" : [{
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS",
      "code" : "890201"
    }]
  }],
  "location" : [{
    "reference" : "Location/location-ejemplo-1"
  }],
  "name" : "Consulta de ejemplo 1"
}

```
