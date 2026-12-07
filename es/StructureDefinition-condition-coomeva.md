# Diagnóstico y problema - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Diagnóstico y problema - Coomeva 

**Usages:**

* Derived from this Profile: [Antecedente patológico - Coomeva](StructureDefinition-condition-history-coomeva.md)
* Refer to this Profile: [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md)
* Examples for this Profile: [Condition/condition-ejemplo-1](Condition-condition-ejemplo-1.md) and [Condition/condition-ejemplo-2](Condition-condition-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-condition-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Condition](http://hl7.org/fhir/R4/condition.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Condition](http://hl7.org/fhir/R4/condition.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Condition.onset[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Condition](http://hl7.org/fhir/R4/condition.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Condition](http://hl7.org/fhir/R4/condition.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Condition.onset[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-condition-coomeva.csv), [Excel](../StructureDefinition-condition-coomeva.xlsx), [Schematron](../StructureDefinition-condition-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "condition-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva",
  "version" : "0.1.0",
  "name" : "ConditionCoomeva",
  "title" : "Diagnóstico y problema - Coomeva",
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
  "description" : "Afirmación diagnóstica personal con código, estado clínico y verificación real. El rol principal o secundario se expresa en el encuentro.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nAfirmación diagnóstica personal con código, estado clínico y verificación real. El rol principal o secundario se expresa en el encuentro.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "sct-concept",
    "uri" : "http://snomed.info/conceptdomain",
    "name" : "SNOMED CT Concept Domain Binding"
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
    "identity" : "sct-attr",
    "uri" : "http://snomed.org/attributebinding",
    "name" : "SNOMED CT Attribute Binding"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Condition",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Condition",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Condition",
      "path" : "Condition"
    },
    {
      "id" : "Condition.identifier",
      "path" : "Condition.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de diagnóstico y problema representada mediante Condition.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Condition.identifier.system",
      "path" : "Condition.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de diagnóstico y problema representada mediante Condition.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Condition.identifier.value",
      "path" : "Condition.identifier.value",
      "short" : "Identificador único del diagnóstico o problema clínico",
      "definition" : "Identificador único del diagnóstico o problema clínico.",
      "comment" : "Diagnosticos:1: Fuente: Obligatorio; tipo: Texto. ID persistente de condición/problema, no código diagnóstico.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Condition.clinicalStatus",
      "path" : "Condition.clinicalStatus",
      "short" : "Activo, recurrencia, remisión, resuelto / Activo, resuelto, desconocido",
      "definition" : "Activo, recurrencia, remisión, resuelto. Activo, resuelto, desconocido.",
      "comment" : "Diagnosticos:6: Fuente: Condicional; tipo: Lista. Active/recurrence/relapse/inactive/remission/resolved; aplicar invariantes de Condition, distinguir verificación. Terminología: CONDCLIN. Antecedentes:6: Fuente: Condicional; tipo: Lista. Estado activo/resuelto; desconocido no es código clinicalStatus R4, no inventarlo. Alternativas FamilyMemberHistory.status 1..1 (estado de registro), Procedure.status 1..1, Observation.status 1..1, no equivalentes clínicos. Terminología: CONDCLIN.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.verificationStatus",
      "path" : "Condition.verificationStatus",
      "short" : "Sospecha, probable, confirmado, descartado",
      "definition" : "Sospecha, probable, confirmado, descartado.",
      "comment" : "Diagnosticos:7: Fuente: Condicional; tipo: Lista. Unconfirmed/provisional/differential/confirmed/refuted/entered-in-error; no codificar probable como confirmed. ConditionRDA fija confirmed en coding de verificación; conservar sospecha/probable/descartado en perfil operacional y no falsear verificación. Terminología: CONDVER.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.category",
      "path" : "Condition.category",
      "short" : "Personal, quirúrgico, familiar, obstétrico, social",
      "definition" : "Personal, quirúrgico, familiar, obstétrico, social.",
      "comment" : "Antecedentes:3: Fuente: Obligatorio; tipo: Lista. Discriminador lógico de enrutamiento: patológico Condition, quirúrgico Procedure, familiar FamilyMemberHistory, obstétrico Condition/Procedure/Observation según hecho, social Observation; no forzar categoría genérica en todos. Terminología: HISTORYCAT.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.code",
      "path" : "Condition.code",
      "short" : "Código diagnóstico estandarizado. (CIE-10) / Antecedente registrado",
      "definition" : "Código diagnóstico estandarizado. (CIE-10) Antecedente registrado.",
      "comment" : "Diagnosticos:3: Fuente: Obligatorio; tipo: Texto. CIE-10 nacional RDA; proponer 1..1; conservar sistema y versión, no intercambiar sólo display. ConditionRDA code 1..1; slices ICD10/ICD11 y huérfanas según versión; verificar regla exacta de presencia. Terminología: ICD10. Antecedentes:4: Fuente: Obligatorio; tipo: Texto/código. Código/descripcion de antecedente personal. Alternativas FamilyMemberHistory.condition.code 1..1, Procedure.code 0..1, Observation.code 1..1 + value 0..1; no asumir equivalencia de catálogos. Terminología: ICD10, CLINICAL, CUPS.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ICD10Codes"
      }
    },
    {
      "id" : "Condition.code.coding",
      "path" : "Condition.code.coding",
      "short" : "Codificaciones equivalentes del concepto",
      "definition" : "Codificaciones equivalentes del concepto. Información de diagnóstico y problema representada mediante Condition.code.coding.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Condition.code.text",
      "path" : "Condition.code.text",
      "short" : "Descripción legible",
      "definition" : "Descripción legible.",
      "comment" : "Diagnosticos:4: Fuente: Obligatorio; tipo: Texto. Descripción clínica original; coding.display representa etiqueta oficial; no reemplazar código obligatorio.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Condition.subject",
      "path" : "Condition.subject",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Diagnosticos:2: Fuente: Obligatorio; tipo: Referencia. Reference Patient; no confundir con familiar en FamilyMemberHistory. Antecedentes:2: Fuente: Obligatorio; tipo: Referencia. Para antecedente patológico personal; rutas alternativas FamilyMemberHistory.patient 1..1, Procedure.subject 1..1 y Observation.subject 0..1 según tipo; no registrar enfermedad familiar como propia.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Condition.encounter",
      "path" : "Condition.encounter",
      "short" : "Diagnóstico y problema · encounter",
      "definition" : "Diagnóstico y problema · encounter. Información de diagnóstico y problema representada mediante Condition.encounter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.onset[x]",
      "path" : "Condition.onset[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Diagnóstico y problema · onset[x]",
      "definition" : "Diagnóstico y problema · onset[x]. Información de diagnóstico y problema representada mediante Condition.onset[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.onset[x]:onsetDateTime",
      "path" : "Condition.onset[x]",
      "sliceName" : "onsetDateTime",
      "short" : "Fecha del evento o inicio cuando se conoce",
      "definition" : "Fecha del evento o inicio cuando se conoce.",
      "comment" : "Antecedentes:5: Fuente: Condicional; tipo: Fecha. Inicio/evento conocido; si quirúrgico Procedure.performed, si familiar FamilyMemberHistory.condition.onset (Age/Range/Period/string en R4) no fecha de diagnóstico arbitraria, si social Observation.effective.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Condition.abatement[x]",
      "path" : "Condition.abatement[x]",
      "short" : "Diagnóstico y problema · abatement[x]",
      "definition" : "Diagnóstico y problema · abatement[x]. Información de diagnóstico y problema representada mediante Condition.abatement[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.recordedDate",
      "path" : "Condition.recordedDate",
      "short" : "Fecha de identificación de la condición",
      "definition" : "Fecha de identificación de la condición.",
      "comment" : "Diagnosticos:8: Fuente: Condicional; tipo: Fecha. Fecha de registro/identificación si corresponde; onset.ofType(dateTime) para inicio clínico, no asumir que coinciden.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.recorder",
      "path" : "Condition.recorder",
      "short" : "Profesional que registra/valida",
      "definition" : "Profesional que registra/valida.",
      "comment" : "Diagnosticos:9: Fuente: Condicional; tipo: Referencia. Profesional registrador; asserter si quien afirma diagnóstico; trazabilidad de validación en Provenance si distinta.",
      "mustSupport" : true
    },
    {
      "id" : "Condition.asserter",
      "path" : "Condition.asserter",
      "short" : "Diagnóstico y problema · asserter",
      "definition" : "Diagnóstico y problema · asserter. Información de diagnóstico y problema representada mediante Condition.asserter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
