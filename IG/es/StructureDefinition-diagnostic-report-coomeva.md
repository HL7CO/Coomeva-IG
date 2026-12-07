# Informe diagnóstico - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Informe diagnóstico - Coomeva 

**Usages:**

* Derived from this Profile: [Informe de imágenes - Coomeva](StructureDefinition-diagnostic-report-imaging-coomeva.md)
* Refer to this Profile: [Revisión clínica de resultado - Coomeva](StructureDefinition-task-result-review-coomeva.md)
* Examples for this Profile: [DiagnosticReport/diagnostic-report-ejemplo-1](DiagnosticReport-diagnostic-report-ejemplo-1.md) and [DiagnosticReport/diagnostic-report-ejemplo-2](DiagnosticReport-diagnostic-report-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-diagnostic-report-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReport](http://hl7.org/fhir/R4/diagnosticreport.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReport](http://hl7.org/fhir/R4/diagnosticreport.html) .

** Summary **

Mandatory: 2 elements
 Must-Support: 12 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [Observación clínica - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva)](StructureDefinition-observation-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [DiagnosticReport](http://hl7.org/fhir/R4/diagnosticreport.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReport](http://hl7.org/fhir/R4/diagnosticreport.html) .

** Summary **

Mandatory: 2 elements
 Must-Support: 12 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [Observación clínica - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva)](StructureDefinition-observation-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-diagnostic-report-coomeva.csv), [Excel](../StructureDefinition-diagnostic-report-coomeva.xlsx), [Schematron](../StructureDefinition-diagnostic-report-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "diagnostic-report-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva",
  "version" : "0.1.0",
  "name" : "DiagnosticReportCoomeva",
  "title" : "Informe diagnóstico - Coomeva",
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
  "description" : "Informe que reúne resultados referenciados y conserva estado, emisión y conclusión separados de cada analito.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nInforme que reúne resultados referenciados y conserva estado, emisión y conclusión separados de cada analito.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "DiagnosticReport",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/DiagnosticReport",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DiagnosticReport",
      "path" : "DiagnosticReport"
    },
    {
      "id" : "DiagnosticReport.identifier",
      "path" : "DiagnosticReport.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de informe diagnóstico representada mediante DiagnosticReport.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.basedOn",
      "path" : "DiagnosticReport.basedOn",
      "short" : "Informe diagnóstico · basedOn",
      "definition" : "Informe diagnóstico · basedOn. Información de informe diagnóstico representada mediante DiagnosticReport.basedOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"]
      }]
    },
    {
      "id" : "DiagnosticReport.status",
      "path" : "DiagnosticReport.status",
      "short" : "Indica si existe resultado/informe / Preliminar, final, corregido",
      "definition" : "Indica si existe resultado/informe. Preliminar, final, corregido.",
      "comment" : "Ordenes:12: Fuente: Condicional; tipo: Booleano. Derivar disponibilidad mediante existencia de DiagnosticReport.basedOn o Observation.basedOn con estado apto; booleano no equivale a completed de orden; si no existe registro, desconocido salvo búsqueda completa. Terminología: REPORTSTATUS. Imagenes:7: Fuente: Obligatorio; tipo: Lista. Preliminary/final/corrected; ImagingStudy.status distinto (available etc.), no copiarlo. Terminología: REPORTSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.category",
      "path" : "DiagnosticReport.category",
      "short" : "Categoría funcional",
      "definition" : "Categoría funcional. Información de informe diagnóstico representada mediante DiagnosticReport.category.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.code",
      "path" : "DiagnosticReport.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de informe diagnóstico representada mediante DiagnosticReport.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.subject",
      "path" : "DiagnosticReport.subject",
      "short" : "Paciente al que corresponde la información",
      "definition" : "Paciente al que corresponde la información. Información de informe diagnóstico representada mediante DiagnosticReport.subject.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.encounter",
      "path" : "DiagnosticReport.encounter",
      "short" : "Informe diagnóstico · encounter",
      "definition" : "Informe diagnóstico · encounter. Información de informe diagnóstico representada mediante DiagnosticReport.encounter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.effective[x]",
      "path" : "DiagnosticReport.effective[x]",
      "short" : "Momento clínico de la observación",
      "definition" : "Momento clínico de la observación. Información de informe diagnóstico representada mediante DiagnosticReport.effective[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.issued",
      "path" : "DiagnosticReport.issued",
      "short" : "Momento de disponibilidad del informe",
      "definition" : "Momento de disponibilidad del informe.",
      "comment" : "Imagenes:6: Fuente: Condicional; tipo: Fecha-hora. Momento en que informe está disponible (instant); distinto de fecha de estudio.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.performer",
      "path" : "DiagnosticReport.performer",
      "short" : "Actor que realizó la actividad",
      "definition" : "Actor que realizó la actividad. Información de informe diagnóstico representada mediante DiagnosticReport.performer.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
      }]
    },
    {
      "id" : "DiagnosticReport.specimen",
      "path" : "DiagnosticReport.specimen",
      "short" : "Informe diagnóstico · specimen",
      "definition" : "Informe diagnóstico · specimen. Información de informe diagnóstico representada mediante DiagnosticReport.specimen.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.result",
      "path" : "DiagnosticReport.result",
      "short" : "Informe diagnóstico · result",
      "definition" : "Informe diagnóstico · result. Información de informe diagnóstico representada mediante DiagnosticReport.result.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva"]
      }]
    },
    {
      "id" : "DiagnosticReport.conclusion",
      "path" : "DiagnosticReport.conclusion",
      "short" : "Conclusión del radiólogo",
      "definition" : "Conclusión del radiólogo.",
      "comment" : "Imagenes:9: Fuente: Condicional; tipo: Texto. Impresión diagnóstica del radiólogo; conclusionCode si se codifica, no condición confirmada automáticamente.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.conclusionCode",
      "path" : "DiagnosticReport.conclusionCode",
      "short" : "Informe diagnóstico · conclusionCode",
      "definition" : "Informe diagnóstico · conclusionCode. Información de informe diagnóstico representada mediante DiagnosticReport.conclusionCode.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.presentedForm",
      "path" : "DiagnosticReport.presentedForm",
      "short" : "Informe diagnóstico · presentedForm",
      "definition" : "Informe diagnóstico · presentedForm. Información de informe diagnóstico representada mediante DiagnosticReport.presentedForm.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
