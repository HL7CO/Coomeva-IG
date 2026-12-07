# Procedimiento - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Procedimiento - Coomeva 

**Usages:**

* Refer to this Profile: [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md)
* Examples for this Profile: [Procedure/procedure-ejemplo-1](Procedure-procedure-ejemplo-1.md) and [Procedure/procedure-ejemplo-2](Procedure-procedure-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-procedure-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Procedure](http://hl7.org/fhir/R4/procedure.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Procedure](http://hl7.org/fhir/R4/procedure.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 12 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Encuentro asistencial - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva)](StructureDefinition-encounter-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Procedure.performed[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Procedure](http://hl7.org/fhir/R4/procedure.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Procedure](http://hl7.org/fhir/R4/procedure.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 12 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Encuentro asistencial - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva)](StructureDefinition-encounter-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Procedure.performed[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-procedure-coomeva.csv), [Excel](../StructureDefinition-procedure-coomeva.xlsx), [Schematron](../StructureDefinition-procedure-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "procedure-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva",
  "version" : "0.1.0",
  "name" : "ProcedureCoomeva",
  "title" : "Procedimiento - Coomeva",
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
  "description" : "Ejecución real o estado de un procedimiento, diferenciada de la oferta y la solicitud.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nEjecución real o estado de un procedimiento, diferenciada de la oferta y la solicitud.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "Procedure",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Procedure",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Procedure",
      "path" : "Procedure",
      "constraint" : [{
        "key" : "coo-procedure-time",
        "severity" : "error",
        "human" : "Un procedimiento en curso o completado registra el momento real de ejecución.",
        "expression" : "(status = 'in-progress' or status = 'completed') implies performed.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"
      }]
    },
    {
      "id" : "Procedure.identifier",
      "path" : "Procedure.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de procedimiento representada mediante Procedure.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.basedOn",
      "path" : "Procedure.basedOn",
      "short" : "Procedimiento · basedOn",
      "definition" : "Procedimiento · basedOn. Información de procedimiento representada mediante Procedure.basedOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"]
      }]
    },
    {
      "id" : "Procedure.status",
      "path" : "Procedure.status",
      "short" : "Preparación, en curso, completado, suspendido, no realizado",
      "definition" : "Preparación, en curso, completado, suspendido, no realizado.",
      "comment" : "Servicios:19: Fuente: Obligatorio; tipo: Lista. Mapear preparation/in-progress/completed/on-hold/not-done/stopped; aclarar suspendido temporal vs definitivo. Terminología: EVENTSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.statusReason",
      "path" : "Procedure.statusReason",
      "short" : "Procedimiento · statusReason",
      "definition" : "Procedimiento · statusReason. Información de procedimiento representada mediante Procedure.statusReason.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.code",
      "path" : "Procedure.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de procedimiento representada mediante Procedure.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/CUPSProcedureCodes"
      }
    },
    {
      "id" : "Procedure.subject",
      "path" : "Procedure.subject",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Servicios:16: Fuente: Obligatorio; tipo: Referencia. Paciente; no referenciar paciente desde HealthcareService.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.encounter",
      "path" : "Procedure.encounter",
      "short" : "Consulta asociada",
      "definition" : "Consulta asociada.",
      "comment" : "Servicios:17: Fuente: Condicional; tipo: Referencia. Encuentro asociado.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"]
      }]
    },
    {
      "id" : "Procedure.performed[x]",
      "path" : "Procedure.performed[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Procedimiento · performed[x]",
      "definition" : "Procedimiento · performed[x]. Información de procedimiento representada mediante Procedure.performed[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performed[x]:performedDateTime",
      "path" : "Procedure.performed[x]",
      "sliceName" : "performedDateTime",
      "short" : "Momento del procedimiento / Fecha efectiva de ejecución",
      "definition" : "Momento del procedimiento. Fecha efectiva de ejecución.",
      "comment" : "Servicios:18: Fuente: Obligatorio; tipo: Fecha-hora. Fecha efectiva; period si intervalo; no fecha programada. El procedimiento requiere también code, status y subject; incorporar código del ítem 1 mediante Procedure.code. Ordenes:11: Fuente: Condicional; tipo: Fecha-hora. Ejecución de procedimiento enlazada por Procedure.basedOn; para examen usar Observation.effective/Specimen.collection/ImagingStudy.started según evento, no ServiceRequest.occurrence.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Procedure.performer",
      "path" : "Procedure.performer",
      "short" : "Actor que realizó la actividad",
      "definition" : "Actor que realizó la actividad. Información de procedimiento representada mediante Procedure.performer.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performer.actor",
      "path" : "Procedure.performer.actor",
      "short" : "Profesional principal que realiza el procedimiento",
      "definition" : "Profesional principal que realiza el procedimiento.",
      "comment" : "Servicios:20: Fuente: Condicional; tipo: Referencia. Dentro de performer 0..*; Reference Practitioner/PractitionerRole/Organization según ejecución.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.outcome",
      "path" : "Procedure.outcome",
      "short" : "Resultado clínico relevante",
      "definition" : "Resultado clínico relevante.",
      "comment" : "Servicios:21: Fuente: Condicional; tipo: Texto. Resultado global; hallazgo clínico medible en Observation vinculada desde un DiagnosticReport o informe vinculado por Procedure.report; no mezclar ambos. Si se trata de hallazgo, Observation.code/value y Procedure.report constituyen ruta alternativa, no duplicar afirmaciones. Terminología: PROCEDUREOUTCOME.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/procedure-outcome"
      }
    },
    {
      "id" : "Procedure.report",
      "path" : "Procedure.report",
      "short" : "Procedimiento · report",
      "definition" : "Procedimiento · report. Información de procedimiento representada mediante Procedure.report.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.complication",
      "path" : "Procedure.complication",
      "short" : "Complicaciones registradas",
      "definition" : "Complicaciones registradas.",
      "comment" : "Servicios:22: Fuente: Condicional; tipo: Texto/código. Nota matriz: si aplica, para procedimientos. Complicaciones codificadas; complicationDetail referencia Condition si registrada; no obligar si sin complicación. Terminología: CLINICAL.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.complicationDetail",
      "path" : "Procedure.complicationDetail",
      "short" : "Procedimiento · complicationDetail",
      "definition" : "Procedimiento · complicationDetail. Información de procedimiento representada mediante Procedure.complicationDetail.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
