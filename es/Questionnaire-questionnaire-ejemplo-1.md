# Instrumento de evaluación — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Questionnaire: (Experimental) 

*  [Vista del árbol](#tabs-tree) 
*  [Ejemplo de renderización](#tabs-sample) 
*  [Lógica de formas](#tabs-logic) 

### Pruebe este cuestionario

### Respuestas a este cuestionario

Actualmente no hay instancias QuestionnaireResponse para este cuestionario definidas en este IG.



## Resource Content

```json
{
  "resourceType" : "Questionnaire",
  "id" : "questionnaire-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-coomeva"]
  },
  "language" : "es-CO",
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/Questionnaire/questionnaire-ejemplo-1",
  "version" : "0.1.0",
  "name" : "InstrumentoSintetico1",
  "status" : "draft",
  "experimental" : true,
  "subjectType" : ["Patient"],
  "date" : "2026-12-07T08:51:37-05:00",
  "publisher" : "Coomeva Medicina Prepagada",
  "contact" : [{
    "name" : "Coomeva Medicina Prepagada",
    "telecom" : [{
      "system" : "url",
      "value" : "https://medicinaprepagada.coomeva.com.co/"
    }]
  },
  {
    "telecom" : [{
      "system" : "url",
      "value" : "https://medicinaprepagada.coomeva.com.co"
    }]
  },
  {
    "name" : "HL7 Colombia",
    "telecom" : [{
      "system" : "url",
      "value" : "http://hl7co.org"
    },
    {
      "system" : "email",
      "value" : "info@hl7co.org"
    }]
  }],
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "item" : [{
    "linkId" : "bienestar",
    "text" : "¿Cómo describe su bienestar hoy?",
    "type" : "string",
    "required" : true
  }]
}

```
