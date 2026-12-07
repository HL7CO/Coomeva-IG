# Revisión clínica de resultado - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Revisión clínica de resultado - Coomeva 

**Usages:**

* Examples for this Profile: [Task/task-result-review-ejemplo-1](Task-task-result-review-ejemplo-1.md) and [Task/task-result-review-ejemplo-2](Task-task-result-review-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-task-result-review-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Task](http://hl7.org/fhir/R4/task.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Task](http://hl7.org/fhir/R4/task.html) .

** Summary **

Mandatory: 2 elements
 Must-Support: 10 elements

**Structures**

This structure refers to these other structures:

* [Informe diagnóstico - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva)](StructureDefinition-diagnostic-report-coomeva.md)
* [Observación clínica - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva)](StructureDefinition-observation-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Task](http://hl7.org/fhir/R4/task.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Task](http://hl7.org/fhir/R4/task.html) .

** Summary **

Mandatory: 2 elements
 Must-Support: 10 elements

**Structures**

This structure refers to these other structures:

* [Informe diagnóstico - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva)](StructureDefinition-diagnostic-report-coomeva.md)
* [Observación clínica - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva)](StructureDefinition-observation-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-task-result-review-coomeva.csv), [Excel](../StructureDefinition-task-result-review-coomeva.xlsx), [Schematron](../StructureDefinition-task-result-review-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "task-result-review-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva",
  "version" : "0.1.0",
  "name" : "TaskResultReviewCoomeva",
  "title" : "Revisión clínica de resultado - Coomeva",
  "status" : "draft",
  "experimental" : false,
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
  "description" : "Actividad de revisión clínica con resultado, responsable y finalización verificable.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nActividad de revisión clínica con resultado, responsable y finalización verificable.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Task",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Task",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Task",
      "path" : "Task",
      "constraint" : [{
        "key" : "coo-review",
        "severity" : "error",
        "human" : "Una revisión completada identifica responsable y fecha de finalización.",
        "expression" : "status = 'completed' implies (owner.exists() and executionPeriod.end.exists())",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva"
      }]
    },
    {
      "id" : "Task.status",
      "path" : "Task.status",
      "short" : "Indica revisión clínica del resultado",
      "definition" : "Indica revisión clínica del resultado.",
      "comment" : "Ordenes:13: Fuente: Condicional; tipo: Booleano. Revisión clínica modelada como Task.focus a resultado/informe, status completed y owner/fecha de revisión; alternativamente Provenance de revisión. Booleano derivado sólo con evidencia. Terminología: TASKSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "Task.intent",
      "path" : "Task.intent",
      "short" : "Intención de la solicitud",
      "definition" : "Intención de la solicitud. Información de revisión clínica de resultado representada mediante Task.intent.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternCode" : "order"
    },
    {
      "id" : "Task.code",
      "path" : "Task.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de revisión clínica de resultado representada mediante Task.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Task.focus",
      "path" : "Task.focus",
      "short" : "Resultado que debe revisarse",
      "definition" : "Resultado que debe revisarse. Información de revisión clínica de resultado representada mediante Task.focus.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Task.for",
      "path" : "Task.for",
      "short" : "Paciente de la actividad",
      "definition" : "Paciente de la actividad. Información de revisión clínica de resultado representada mediante Task.for.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Task.executionPeriod",
      "path" : "Task.executionPeriod",
      "short" : "Revisión clínica de resultado · executionPeriod",
      "definition" : "Revisión clínica de resultado · executionPeriod. Información de revisión clínica de resultado representada mediante Task.executionPeriod.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Task.authoredOn",
      "path" : "Task.authoredOn",
      "short" : "Fecha de emisión de la solicitud",
      "definition" : "Fecha de emisión de la solicitud. Información de revisión clínica de resultado representada mediante Task.authoredOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Task.lastModified",
      "path" : "Task.lastModified",
      "short" : "Revisión clínica de resultado · lastModified",
      "definition" : "Revisión clínica de resultado · lastModified. Información de revisión clínica de resultado representada mediante Task.lastModified.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Task.requester",
      "path" : "Task.requester",
      "short" : "Profesional solicitante",
      "definition" : "Profesional solicitante. Información de revisión clínica de resultado representada mediante Task.requester.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Task.owner",
      "path" : "Task.owner",
      "short" : "Responsable de la actividad",
      "definition" : "Responsable de la actividad. Información de revisión clínica de resultado representada mediante Task.owner.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Task.output",
      "path" : "Task.output",
      "short" : "Revisión clínica de resultado · output",
      "definition" : "Revisión clínica de resultado · output. Información de revisión clínica de resultado representada mediante Task.output.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
