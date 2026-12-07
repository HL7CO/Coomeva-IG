# Orden de servicio - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Orden de servicio - Coomeva 

**Usages:**

* Refer to this Profile: [Cita programada - Coomeva](StructureDefinition-appointment-coomeva.md), [Informe diagnóstico - Coomeva](StructureDefinition-diagnostic-report-coomeva.md), [Resultado de laboratorio - Coomeva](StructureDefinition-observation-laboratory-coomeva.md), [Procedimiento - Coomeva](StructureDefinition-procedure-coomeva.md) and [Espécimen - Coomeva](StructureDefinition-specimen-coomeva.md)
* Examples for this Profile: [ServiceRequest/service-request-ejemplo-1](ServiceRequest-service-request-ejemplo-1.md) and [ServiceRequest/service-request-ejemplo-2](ServiceRequest-service-request-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-service-request-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ServiceRequest](http://hl7.org/fhir/R4/servicerequest.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ServiceRequest](http://hl7.org/fhir/R4/servicerequest.html) .

** Summary **

Mandatory: 7 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of ServiceRequest.occurrence[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [ServiceRequest](http://hl7.org/fhir/R4/servicerequest.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ServiceRequest](http://hl7.org/fhir/R4/servicerequest.html) .

** Summary **

Mandatory: 7 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of ServiceRequest.occurrence[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-service-request-coomeva.csv), [Excel](../StructureDefinition-service-request-coomeva.xlsx), [Schematron](../StructureDefinition-service-request-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "service-request-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva",
  "version" : "0.1.0",
  "name" : "ServiceRequestCoomeva",
  "title" : "Orden de servicio - Coomeva",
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
  "description" : "Solicitud de procedimiento, laboratorio o imágenes, con prioridad y fecha prevista distintas de la ejecución.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSolicitud de procedimiento, laboratorio o imágenes, con prioridad y fecha prevista distintas de la ejecución.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  },
  {
    "identity" : "quick",
    "uri" : "http://siframework.org/cqf",
    "name" : "Quality Improvement and Clinical Knowledge (QUICK)"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "ServiceRequest",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/ServiceRequest",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "ServiceRequest",
      "path" : "ServiceRequest"
    },
    {
      "id" : "ServiceRequest.identifier",
      "path" : "ServiceRequest.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de orden de servicio representada mediante ServiceRequest.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.identifier.system",
      "path" : "ServiceRequest.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de orden de servicio representada mediante ServiceRequest.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.identifier.value",
      "path" : "ServiceRequest.identifier.value",
      "short" : "Identificador único de la orden de laboratorio / Identificador único de la orden clínica",
      "definition" : "Identificador único de la orden de laboratorio. Identificador único de la orden clínica.",
      "comment" : "Laboratorios:1: Fuente: Obligatorio; tipo: Texto. Orden persistente; Observation.basedOn y DiagnosticReport.basedOn enlazan la orden, no confundir ID resultado. Ordenes:1: Fuente: Obligatorio; tipo: Texto. ID de orden clínica, distinto de ID de ejecución; usar requisition si agrupador de varias órdenes.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.requisition",
      "path" : "ServiceRequest.requisition",
      "short" : "Orden de servicio · requisition",
      "definition" : "Orden de servicio · requisition. Información de orden de servicio representada mediante ServiceRequest.requisition.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.status",
      "path" : "ServiceRequest.status",
      "short" : "Borrador, activa, completada, cancelada, revocada",
      "definition" : "Borrador, activa, completada, cancelada, revocada.",
      "comment" : "Ordenes:9: Fuente: Obligatorio; tipo: Lista. Draft/active/completed/revoked; cancelada y revocada deben diferenciar motivo si fuente lo requiere; intent=order obligatorio para orden efectiva. Terminología: REQSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.intent",
      "path" : "ServiceRequest.intent",
      "short" : "Intención de la solicitud",
      "definition" : "Intención de la solicitud. Información de orden de servicio representada mediante ServiceRequest.intent.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternCode" : "order"
    },
    {
      "id" : "ServiceRequest.category",
      "path" : "ServiceRequest.category",
      "short" : "Laboratorio, imagen, procedimiento, interconsulta, terapia u otra",
      "definition" : "Laboratorio, imagen, procedimiento, interconsulta, terapia u otra.",
      "comment" : "Ordenes:4: Fuente: Obligatorio; tipo: Lista. Categoría laboratorio/imágenes/interconsulta/terapia; no usar como código CUPS del servicio. Terminología: ORDERCAT.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/servicerequest-category"
      }
    },
    {
      "id" : "ServiceRequest.priority",
      "path" : "ServiceRequest.priority",
      "short" : "Rutina, urgente, ASAP, STAT u otra",
      "definition" : "Rutina, urgente, ASAP, STAT u otra.",
      "comment" : "Ordenes:8: Fuente: Condicional; tipo: Lista. Routine/urgent/asap/stat; homologación explícita. Terminología: REQPRIORITY.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.code",
      "path" : "ServiceRequest.code",
      "short" : "Servicio o examen ordenado",
      "definition" : "Servicio o examen ordenado.",
      "comment" : "Ordenes:5: Fuente: Obligatorio; tipo: Texto/código. RDA CUPSProcedureCodes para procedimiento; LOINC adicional en solicitudes de laboratorio cuando proceda; proponer 1..1. Terminología: CUPS, LOINC.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/CUPSProcedureCodes"
      }
    },
    {
      "id" : "ServiceRequest.subject",
      "path" : "ServiceRequest.subject",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Ordenes:2: Fuente: Obligatorio; tipo: Referencia. Paciente; proponer Reference Patient.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.encounter",
      "path" : "ServiceRequest.encounter",
      "short" : "Consulta asociada",
      "definition" : "Consulta asociada.",
      "comment" : "Ordenes:3: Fuente: Condicional; tipo: Referencia. Encuentro de generación de la orden.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.occurrence[x]",
      "path" : "ServiceRequest.occurrence[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Orden de servicio · occurrence[x]",
      "definition" : "Orden de servicio · occurrence[x]. Información de orden de servicio representada mediante ServiceRequest.occurrence[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.occurrence[x]:occurrenceDateTime",
      "path" : "ServiceRequest.occurrence[x]",
      "sliceName" : "occurrenceDateTime",
      "short" : "Fecha asignada para ejecución",
      "definition" : "Fecha asignada para ejecución.",
      "comment" : "Ordenes:10: Fuente: Condicional; tipo: Fecha-hora. Fecha prevista; Appointment.start para agenda confirmada; no reemplaza fecha realizada.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "ServiceRequest.authoredOn",
      "path" : "ServiceRequest.authoredOn",
      "short" : "Momento de generación de la orden / Momento de solicitud",
      "definition" : "Momento de generación de la orden. Momento de solicitud.",
      "comment" : "Laboratorios:6: Fuente: Obligatorio; tipo: Fecha-hora. Fecha/hora de solicitud. Ordenes:6: Fuente: Obligatorio; tipo: Fecha-hora. Fecha/hora de emisión; no confundir con ocurrencia programada.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.requester",
      "path" : "ServiceRequest.requester",
      "short" : "Profesional que solicitó el examen / Profesional que solicita",
      "definition" : "Profesional que solicitó el examen. Profesional que solicita.",
      "comment" : "Laboratorios:5: Fuente: Condicional; tipo: Referencia. Ordenante, no ejecutor ni validador. Ordenes:7: Fuente: Obligatorio; tipo: Referencia. Ordenante; proponer obligatorio; diferenciar performer.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.performer",
      "path" : "ServiceRequest.performer",
      "short" : "Actor que realizó la actividad",
      "definition" : "Actor que realizó la actividad. Información de orden de servicio representada mediante ServiceRequest.performer.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.reasonCode",
      "path" : "ServiceRequest.reasonCode",
      "short" : "Orden de servicio · reasonCode",
      "definition" : "Orden de servicio · reasonCode. Información de orden de servicio representada mediante ServiceRequest.reasonCode.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ServiceRequest.reasonReference",
      "path" : "ServiceRequest.reasonReference",
      "short" : "Orden de servicio · reasonReference",
      "definition" : "Orden de servicio · reasonReference. Información de orden de servicio representada mediante ServiceRequest.reasonReference.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
