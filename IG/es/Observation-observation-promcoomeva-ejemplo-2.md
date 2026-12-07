# Puntaje de instrumento PROM — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Observation: Puntaje de instrumento PROM — escenario 2



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "observation-promcoomeva-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva"]
  },
  "language" : "es-CO",
  "extension" : [{
    "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva",
    "valueString" : "PHQ-9 suma de nueve ítems; algoritmo 1999"
  }],
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/observation",
    "value" : "observation-promcoomeva-002"
  }],
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "version" : "PHQ-9-1999",
      "code" : "44261-6"
    }]
  },
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "effectiveDateTime" : "2026-12-01T09:20:00-05:00",
  "valueInteger" : 6
}

```
