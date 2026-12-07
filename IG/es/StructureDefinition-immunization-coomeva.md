# Inmunización - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Inmunización - Coomeva 

**Usages:**

* Examples for this Profile: [Immunization/immunization-ejemplo-1](Immunization-immunization-ejemplo-1.md) and [Immunization/immunization-ejemplo-2](Immunization-immunization-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-immunization-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Immunization](http://hl7.org/fhir/R4/immunization.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Immunization](http://hl7.org/fhir/R4/immunization.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 13 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Immunization](http://hl7.org/fhir/R4/immunization.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Immunization](http://hl7.org/fhir/R4/immunization.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 13 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-immunization-coomeva.csv), [Excel](../StructureDefinition-immunization-coomeva.xlsx), [Schematron](../StructureDefinition-immunization-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "immunization-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva",
  "version" : "0.1.0",
  "name" : "ImmunizationCoomeva",
  "title" : "Inmunización - Coomeva",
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
  "description" : "Registro de aplicación o no realización de vacuna, lote y secuencia de dosis; no afirma aplicación cuando no ocurrió.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nRegistro de aplicación o no realización de vacuna, lote y secuencia de dosis; no afirma aplicación cuando no ocurrió.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Immunization",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Immunization",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Immunization",
      "path" : "Immunization",
      "constraint" : [{
        "key" : "coo-not-done",
        "severity" : "error",
        "human" : "Una vacunación no realizada debe indicar el motivo.",
        "expression" : "status = 'not-done' implies statusReason.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva"
      }]
    },
    {
      "id" : "Immunization.identifier",
      "path" : "Immunization.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de inmunización representada mediante Immunization.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Immunization.identifier.system",
      "path" : "Immunization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de inmunización representada mediante Immunization.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Immunization.identifier.value",
      "path" : "Immunization.identifier.value",
      "short" : "Identificador del registro",
      "definition" : "Identificador del registro.",
      "comment" : "Inmunizaciones:1: Fuente: Obligatorio; tipo: Texto. Identificador persistente de la aplicación.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Immunization.status",
      "path" : "Immunization.status",
      "short" : "Completada, no realizada, error",
      "definition" : "Completada, no realizada, error.",
      "comment" : "Inmunizaciones:7: Fuente: Obligatorio; tipo: Lista. Completed/not-done/entered-in-error; no realizada requiere statusReason si disponible; entered-in-error no significa no aplicación. RDA consultado fija completed; verificar paquete 1.0.3 antes de derivar. Terminología: IMMSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.statusReason",
      "path" : "Immunization.statusReason",
      "short" : "Inmunización · statusReason",
      "definition" : "Inmunización · statusReason. Información de inmunización representada mediante Immunization.statusReason.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.vaccineCode",
      "path" : "Immunization.vaccineCode",
      "short" : "Vacuna administrada",
      "definition" : "Vacuna administrada.",
      "comment" : "Inmunizaciones:3: Fuente: Obligatorio; tipo: Texto/código. Código de vacuna, priorizar binding RDA si existe; verificar catálogo PAI y producto IUM/ATC si corresponde; texto no reemplaza código exigido localmente. Página consultada 1.0.0 muestra binding example FHIR vaccine-code; verificar 1.0.3 antes de declarar conformidad. Terminología: VACCINE.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/vaccine-code"
      }
    },
    {
      "id" : "Immunization.patient",
      "path" : "Immunization.patient",
      "short" : "Paciente vacunado",
      "definition" : "Paciente vacunado.",
      "comment" : "Inmunizaciones:2: Fuente: Obligatorio; tipo: Referencia. Reference Patient vacunado.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Immunization.encounter",
      "path" : "Immunization.encounter",
      "short" : "Inmunización · encounter",
      "definition" : "Inmunización · encounter. Información de inmunización representada mediante Immunization.encounter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.occurrence[x]",
      "path" : "Immunization.occurrence[x]",
      "short" : "Inmunización · occurrence[x]",
      "definition" : "Inmunización · occurrence[x]. Información de inmunización representada mediante Immunization.occurrence[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "dateTime"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Immunization.lotNumber",
      "path" : "Immunization.lotNumber",
      "short" : "Lote administrado",
      "definition" : "Lote administrado.",
      "comment" : "Inmunizaciones:6: Fuente: Condicional; tipo: Texto. String, lote real administrado; no fabricar lote.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.performer",
      "path" : "Immunization.performer",
      "short" : "Actor que realizó la actividad",
      "definition" : "Actor que realizó la actividad. Información de inmunización representada mediante Immunization.performer.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.protocolApplied",
      "path" : "Immunization.protocolApplied",
      "short" : "Inmunización · protocolApplied",
      "definition" : "Inmunización · protocolApplied. Información de inmunización representada mediante Immunization.protocolApplied.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Immunization.protocolApplied.doseNumber[x]",
      "path" : "Immunization.protocolApplied.doseNumber[x]",
      "short" : "Número o secuencia de dosis",
      "definition" : "Número o secuencia de dosis.",
      "comment" : "Inmunizaciones:5: Fuente: Condicional; tipo: Texto/número. Número positivo o string de secuencia dentro de protocolApplied 0..*; no confundir con doseQuantity.",
      "mustSupport" : true
    }]
  }
}

```
