# Cita programada — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Appointment: Cita programada — escenario 2



## Resource Content

```json
{
  "resourceType" : "Appointment",
  "id" : "appointment-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/appointment-coomeva"]
  },
  "language" : "es-CO",
  "status" : "booked",
  "start" : "2026-12-10T08:00:00-05:00",
  "end" : "2026-12-10T08:30:00-05:00",
  "participant" : [{
    "actor" : {
      "reference" : "Patient/patient-ejemplo-2"
    },
    "status" : "accepted"
  },
  {
    "actor" : {
      "reference" : "PractitionerRole/practitioner-role-ejemplo-2"
    },
    "status" : "accepted"
  }]
}

```
