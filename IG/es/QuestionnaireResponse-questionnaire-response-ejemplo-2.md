# Respuestas de evaluación — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo QuestionnaireResponse: Respuestas de evaluación — escenario 2



## Resource Content

```json
{
  "resourceType" : "QuestionnaireResponse",
  "id" : "questionnaire-response-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva"]
  },
  "language" : "es-CO",
  "questionnaire" : "https://salud.coomeva.com.co/interoperabilidad/IG/Questionnaire/questionnaire-ejemplo-2|0.1.0",
  "status" : "completed",
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "authored" : "2026-12-01T09:00:00-05:00",
  "source" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "item" : [{
    "linkId" : "bienestar",
    "answer" : [{
      "valueString" : "Con cansancio"
    }]
  }]
}

```
