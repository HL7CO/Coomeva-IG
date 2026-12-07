# Antecedente familiar - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Antecedente familiar - Coomeva 

**Usages:**

* Examples for this Profile: [FamilyMemberHistory/family-member-history-ejemplo-1](FamilyMemberHistory-family-member-history-ejemplo-1.md) and [FamilyMemberHistory/family-member-history-ejemplo-2](FamilyMemberHistory-family-member-history-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-family-member-history-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [FamilyMemberHistory](http://hl7.org/fhir/R4/familymemberhistory.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [FamilyMemberHistory](http://hl7.org/fhir/R4/familymemberhistory.html) .

** Summary **

Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [FamilyMemberHistory](http://hl7.org/fhir/R4/familymemberhistory.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [FamilyMemberHistory](http://hl7.org/fhir/R4/familymemberhistory.html) .

** Summary **

Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-family-member-history-coomeva.csv), [Excel](../StructureDefinition-family-member-history-coomeva.xlsx), [Schematron](../StructureDefinition-family-member-history-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "family-member-history-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/family-member-history-coomeva",
  "version" : "0.1.0",
  "name" : "FamilyMemberHistoryCoomeva",
  "title" : "Antecedente familiar - Coomeva",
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
  "description" : "Historia de un familiar relacionada con el paciente, parentesco y condiciones, sin atribuir la enfermedad al paciente.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nHistoria de un familiar relacionada con el paciente, parentesco y condiciones, sin atribuir la enfermedad al paciente.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "FamilyMemberHistory",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/FamilyMemberHistory",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "FamilyMemberHistory",
      "path" : "FamilyMemberHistory"
    },
    {
      "id" : "FamilyMemberHistory.status",
      "path" : "FamilyMemberHistory.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de antecedente familiar representada mediante FamilyMemberHistory.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.patient",
      "path" : "FamilyMemberHistory.patient",
      "short" : "Paciente relacionado",
      "definition" : "Paciente relacionado. Información de antecedente familiar representada mediante FamilyMemberHistory.patient.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.date",
      "path" : "FamilyMemberHistory.date",
      "short" : "Antecedente familiar · date",
      "definition" : "Antecedente familiar · date. Información de antecedente familiar representada mediante FamilyMemberHistory.date.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.relationship",
      "path" : "FamilyMemberHistory.relationship",
      "short" : "Para antecedente familiar",
      "definition" : "Para antecedente familiar.",
      "comment" : "Antecedentes:7: Fuente: Condicional; tipo: Lista. Parentesco de familiar, sólo tipo familiar; diferenciar familiar afectado de paciente; condición en FamilyMemberHistory.condition.code. Terminología: KINSHIP.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ParentescoAntecedenteCodigos"
      }
    },
    {
      "id" : "FamilyMemberHistory.note",
      "path" : "FamilyMemberHistory.note",
      "short" : "Anotaciones clínicas",
      "definition" : "Anotaciones clínicas. Información de antecedente familiar representada mediante FamilyMemberHistory.note.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.condition",
      "path" : "FamilyMemberHistory.condition",
      "short" : "Antecedente familiar · condition",
      "definition" : "Antecedente familiar · condition. Información de antecedente familiar representada mediante FamilyMemberHistory.condition.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.condition.code",
      "path" : "FamilyMemberHistory.condition.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de antecedente familiar representada mediante FamilyMemberHistory.condition.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ICD10Codes"
      }
    },
    {
      "id" : "FamilyMemberHistory.condition.outcome",
      "path" : "FamilyMemberHistory.condition.outcome",
      "short" : "Antecedente familiar · condition.outcome",
      "definition" : "Antecedente familiar · condition.outcome. Información de antecedente familiar representada mediante FamilyMemberHistory.condition.outcome.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "FamilyMemberHistory.condition.onset[x]",
      "path" : "FamilyMemberHistory.condition.onset[x]",
      "short" : "Antecedente familiar · condition.onset[x]",
      "definition" : "Antecedente familiar · condition.onset[x]. Información de antecedente familiar representada mediante FamilyMemberHistory.condition.onset[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
