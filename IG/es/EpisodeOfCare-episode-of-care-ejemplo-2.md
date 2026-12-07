# Episodio de seguimiento — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo EpisodeOfCare: Episodio de seguimiento — escenario 2



## Resource Content

```json
{
  "resourceType" : "EpisodeOfCare",
  "id" : "episode-of-care-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/episode-of-care-coomeva"]
  },
  "language" : "es-CO",
  "status" : "active",
  "type" : [{
    "text" : "Seguimiento longitudinal de ejemplo"
  }],
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "managingOrganization" : {
    "reference" : "Organization/organization-provider-ejemplo-2"
  },
  "period" : {
    "start" : "2026-01-01"
  }
}

```
