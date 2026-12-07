# Alerta clínica - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Alerta clínica - Coomeva 

**Usages:**

* Examples for this Profile: [DetectedIssue/detected-issue-ejemplo-1](DetectedIssue-detected-issue-ejemplo-1.md) and [DetectedIssue/detected-issue-ejemplo-2](DetectedIssue-detected-issue-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-detected-issue-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DetectedIssue](http://hl7.org/fhir/R4/detectedissue.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DetectedIssue](http://hl7.org/fhir/R4/detectedissue.html) .

** Summary **

Mandatory: 5 elements
 Must-Support: 10 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Monitoreo remoto - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva)](StructureDefinition-observation-remote-monitoring-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [DetectedIssue](http://hl7.org/fhir/R4/detectedissue.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DetectedIssue](http://hl7.org/fhir/R4/detectedissue.html) .

** Summary **

Mandatory: 5 elements
 Must-Support: 10 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Monitoreo remoto - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva)](StructureDefinition-observation-remote-monitoring-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-detected-issue-coomeva.csv), [Excel](../StructureDefinition-detected-issue-coomeva.xlsx), [Schematron](../StructureDefinition-detected-issue-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "detected-issue-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/detected-issue-coomeva",
  "version" : "0.1.0",
  "name" : "DetectedIssueCoomeva",
  "title" : "Alerta clínica - Coomeva",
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
  "description" : "Evento de riesgo o alerta clínica identificado con paciente y evidencia. No se genera únicamente a partir de interpretación anormal.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nEvento de riesgo o alerta clínica identificado con paciente y evidencia. No se genera únicamente a partir de interpretación anormal.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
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
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "DetectedIssue",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/DetectedIssue",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DetectedIssue",
      "path" : "DetectedIssue"
    },
    {
      "id" : "DetectedIssue.status",
      "path" : "DetectedIssue.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de alerta clínica representada mediante DetectedIssue.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.code",
      "path" : "DetectedIssue.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de alerta clínica representada mediante DetectedIssue.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.severity",
      "path" : "DetectedIssue.severity",
      "short" : "Alerta clínica · severity",
      "definition" : "Alerta clínica · severity. Información de alerta clínica representada mediante DetectedIssue.severity.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.patient",
      "path" : "DetectedIssue.patient",
      "short" : "Paciente relacionado",
      "definition" : "Paciente relacionado. Información de alerta clínica representada mediante DetectedIssue.patient.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.identified[x]",
      "path" : "DetectedIssue.identified[x]",
      "short" : "Alerta clínica · identified[x]",
      "definition" : "Alerta clínica · identified[x]. Información de alerta clínica representada mediante DetectedIssue.identified[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.author",
      "path" : "DetectedIssue.author",
      "short" : "Alerta clínica · author",
      "definition" : "Alerta clínica · author. Información de alerta clínica representada mediante DetectedIssue.author.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.evidence",
      "path" : "DetectedIssue.evidence",
      "short" : "Alerta clínica · evidence",
      "definition" : "Alerta clínica · evidence. Información de alerta clínica representada mediante DetectedIssue.evidence.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.evidence.detail",
      "path" : "DetectedIssue.evidence.detail",
      "short" : "Indica si el dato disparó una regla",
      "definition" : "Indica si el dato disparó una regla.",
      "comment" : "Monitoreo_Remoto:9: Fuente: Condicional; tipo: Booleano. Si alerta clínica concreta, referencia Observation y DetectedIssue.patient/status/code; para notificación/flujo usar Flag/Task/Communication según significado. Booleano derivado de evento de regla registrado; no sustituir por interpretation anormal. Terminología: ALERT.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.detail",
      "path" : "DetectedIssue.detail",
      "short" : "Alerta clínica · detail",
      "definition" : "Alerta clínica · detail. Información de alerta clínica representada mediante DetectedIssue.detail.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DetectedIssue.mitigation",
      "path" : "DetectedIssue.mitigation",
      "short" : "Alerta clínica · mitigation",
      "definition" : "Alerta clínica · mitigation. Información de alerta clínica representada mediante DetectedIssue.mitigation.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
