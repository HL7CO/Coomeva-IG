# Antecedente patológico - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Antecedente patológico - Coomeva 

**Usages:**

* Examples for this Profile: [Condition/condition-history-ejemplo-1](Condition-condition-history-ejemplo-1.md) and [Condition/condition-history-ejemplo-2](Condition-condition-history-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-condition-history-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ConditionCoomeva](StructureDefinition-condition-coomeva.md) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ConditionCoomeva](StructureDefinition-condition-coomeva.md) .

** Summary **

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [ConditionCoomeva](StructureDefinition-condition-coomeva.md) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ConditionCoomeva](StructureDefinition-condition-coomeva.md) .

** Summary **

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-condition-history-coomeva.csv), [Excel](../StructureDefinition-condition-history-coomeva.xlsx), [Schematron](../StructureDefinition-condition-history-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "condition-history-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-history-coomeva",
  "version" : "0.1.0",
  "name" : "ConditionHistoryCoomeva",
  "title" : "Antecedente patológico - Coomeva",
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
  "description" : "Antecedente patológico personal. Antecedentes familiares, intervenciones y hábitos se registran en sus recursos específicos.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nAntecedente patológico personal. Antecedentes familiares, intervenciones y hábitos se registran en sus recursos específicos.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "baseDefinition" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Condition",
      "path" : "Condition"
    },
    {
      "id" : "Condition.clinicalStatus",
      "path" : "Condition.clinicalStatus",
      "short" : "Activo, resuelto, desconocido",
      "definition" : "Activo, resuelto, desconocido.",
      "comment" : "Antecedentes:6: Fuente: Condicional; tipo: Lista. Estado activo/resuelto; desconocido no es código clinicalStatus R4, no inventarlo. Alternativas FamilyMemberHistory.status 1..1 (estado de registro), Procedure.status 1..1, Observation.status 1..1, no equivalentes clínicos. Terminología: CONDCLIN."
    },
    {
      "id" : "Condition.category",
      "path" : "Condition.category",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-category",
          "code" : "problem-list-item"
        }]
      }
    },
    {
      "id" : "Condition.code",
      "path" : "Condition.code",
      "short" : "Antecedente registrado",
      "definition" : "Antecedente registrado.",
      "comment" : "Antecedentes:4: Fuente: Obligatorio; tipo: Texto/código. Código/descripcion de antecedente personal. Alternativas FamilyMemberHistory.condition.code 1..1, Procedure.code 0..1, Observation.code 1..1 + value 0..1; no asumir equivalencia de catálogos. Terminología: ICD10, CLINICAL, CUPS."
    },
    {
      "id" : "Condition.subject",
      "path" : "Condition.subject",
      "comment" : "Antecedentes:2: Fuente: Obligatorio; tipo: Referencia. Para antecedente patológico personal; rutas alternativas FamilyMemberHistory.patient 1..1, Procedure.subject 1..1 y Observation.subject 0..1 según tipo; no registrar enfermedad familiar como propia."
    },
    {
      "id" : "Condition.onset[x]",
      "path" : "Condition.onset[x]",
      "short" : "Antecedente patológico · onset[x]",
      "definition" : "Antecedente patológico · onset[x]. Información de antecedente patológico representada mediante Condition.onset[x]."
    },
    {
      "id" : "Condition.abatement[x]",
      "path" : "Condition.abatement[x]",
      "short" : "Antecedente patológico · abatement[x]",
      "definition" : "Antecedente patológico · abatement[x]. Información de antecedente patológico representada mediante Condition.abatement[x]."
    },
    {
      "id" : "Condition.recordedDate",
      "path" : "Condition.recordedDate",
      "short" : "Fecha de registro",
      "definition" : "Fecha de registro. Información de antecedente patológico representada mediante Condition.recordedDate.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    }]
  }
}

```
