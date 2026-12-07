# Solicitud de autorización financiera - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Solicitud de autorización financiera - Coomeva 

**Usages:**

* Examples for this Profile: [Claim/claim-ejemplo-1](Claim-claim-ejemplo-1.md) and [Claim/claim-ejemplo-2](Claim-claim-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-claim-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Claim](http://hl7.org/fhir/R4/claim.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Claim](http://hl7.org/fhir/R4/claim.html) .

** Summary **

Must-Support: 11 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Cobertura - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva)](StructureDefinition-coverage-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Claim](http://hl7.org/fhir/R4/claim.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Claim](http://hl7.org/fhir/R4/claim.html) .

** Summary **

Must-Support: 11 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Cobertura - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva)](StructureDefinition-coverage-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-claim-coomeva.csv), [Excel](../StructureDefinition-claim-coomeva.xlsx), [Schematron](../StructureDefinition-claim-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "claim-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/claim-coomeva",
  "version" : "0.1.0",
  "name" : "ClaimCoomeva",
  "title" : "Solicitud de autorización financiera - Coomeva",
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
  "description" : "Solicitud individual de autorización financiera; no representa la regla de acceso del catálogo de servicios.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSolicitud individual de autorización financiera; no representa la regla de acceso del catálogo de servicios.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Claim",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Claim",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Claim",
      "path" : "Claim"
    },
    {
      "id" : "Claim.identifier",
      "path" : "Claim.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de solicitud de autorización financiera representada mediante Claim.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.status",
      "path" : "Claim.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de solicitud de autorización financiera representada mediante Claim.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.type",
      "path" : "Claim.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de solicitud de autorización financiera representada mediante Claim.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.use",
      "path" : "Claim.use",
      "short" : "Uso del dato en su contexto",
      "definition" : "Uso del dato en su contexto. Información de solicitud de autorización financiera representada mediante Claim.use.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternCode" : "preauthorization"
    },
    {
      "id" : "Claim.patient",
      "path" : "Claim.patient",
      "short" : "Paciente relacionado",
      "definition" : "Paciente relacionado. Información de solicitud de autorización financiera representada mediante Claim.patient.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Claim.created",
      "path" : "Claim.created",
      "short" : "Fecha de creación",
      "definition" : "Fecha de creación. Información de solicitud de autorización financiera representada mediante Claim.created.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.provider",
      "path" : "Claim.provider",
      "short" : "Solicitud de autorización financiera · provider",
      "definition" : "Solicitud de autorización financiera · provider. Información de solicitud de autorización financiera representada mediante Claim.provider.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Claim.priority",
      "path" : "Claim.priority",
      "short" : "Prioridad de atención",
      "definition" : "Prioridad de atención. Información de solicitud de autorización financiera representada mediante Claim.priority.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.diagnosis",
      "path" : "Claim.diagnosis",
      "short" : "Solicitud de autorización financiera · diagnosis",
      "definition" : "Solicitud de autorización financiera · diagnosis. Información de solicitud de autorización financiera representada mediante Claim.diagnosis.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.procedure",
      "path" : "Claim.procedure",
      "short" : "Solicitud de autorización financiera · procedure",
      "definition" : "Solicitud de autorización financiera · procedure. Información de solicitud de autorización financiera representada mediante Claim.procedure.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.insurance",
      "path" : "Claim.insurance",
      "short" : "Cobertura de la autorización",
      "definition" : "Cobertura de la autorización. Información de solicitud de autorización financiera representada mediante Claim.insurance.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Claim.insurance.coverage",
      "path" : "Claim.insurance.coverage",
      "short" : "Cobertura de la autorización",
      "definition" : "Cobertura de la autorización. Información de solicitud de autorización financiera representada mediante Claim.insurance.coverage.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva"]
      }]
    },
    {
      "id" : "Claim.item",
      "path" : "Claim.item",
      "short" : "Elemento del instrumento o detalle del evento",
      "definition" : "Elemento del instrumento o detalle del evento. Información de solicitud de autorización financiera representada mediante Claim.item.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
