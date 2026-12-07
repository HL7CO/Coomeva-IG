# Medicamento - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Medicamento - Coomeva 

**Usages:**

* Refer to this Profile: [Administración de medicamento - Coomeva](StructureDefinition-medication-administration-coomeva.md), [Dispensación - Coomeva](StructureDefinition-medication-dispense-coomeva.md) and [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md)
* Examples for this Profile: [Medication/medication-ejemplo-1](Medication-medication-ejemplo-1.md) and [Medication/medication-ejemplo-2](Medication-medication-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-medication-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Medication](http://hl7.org/fhir/R4/medication.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Medication](http://hl7.org/fhir/R4/medication.html) .

** Summary **

Mandatory: 1 element(2 nested mandatory elements)
 Must-Support: 8 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Medication](http://hl7.org/fhir/R4/medication.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Medication](http://hl7.org/fhir/R4/medication.html) .

** Summary **

Mandatory: 1 element(2 nested mandatory elements)
 Must-Support: 8 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-medication-coomeva.csv), [Excel](../StructureDefinition-medication-coomeva.xlsx), [Schematron](../StructureDefinition-medication-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "medication-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva",
  "version" : "0.1.0",
  "name" : "MedicationCoomeva",
  "title" : "Medicamento - Coomeva",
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
  "description" : "Identidad del producto, forma e ingredientes; la concentración se expresa como razón, separada de la dosis.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nIdentidad del producto, forma e ingredientes; la concentración se expresa como razón, separada de la dosis.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "script10.6",
    "uri" : "http://ncpdp.org/SCRIPT10_6",
    "name" : "Mapping to NCPDP SCRIPT 10.6"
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
  "type" : "Medication",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Medication",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Medication",
      "path" : "Medication"
    },
    {
      "id" : "Medication.identifier",
      "path" : "Medication.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de medicamento representada mediante Medication.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.code",
      "path" : "Medication.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de medicamento representada mediante Medication.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/medication-codes-coomeva-vs"
      }
    },
    {
      "id" : "Medication.status",
      "path" : "Medication.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de medicamento representada mediante Medication.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.form",
      "path" : "Medication.form",
      "short" : "Medicamento · form",
      "definition" : "Medicamento · form. Información de medicamento representada mediante Medication.form.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.ingredient",
      "path" : "Medication.ingredient",
      "short" : "Medicamento · ingredient",
      "definition" : "Medicamento · ingredient. Información de medicamento representada mediante Medication.ingredient.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.ingredient.item[x]",
      "path" : "Medication.ingredient.item[x]",
      "short" : "Medicamento · ingredient.item[x]",
      "definition" : "Medicamento · ingredient.item[x]. Información de medicamento representada mediante Medication.ingredient.item[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.ingredient.strength",
      "path" : "Medication.ingredient.strength",
      "short" : "Concentración y presentación",
      "definition" : "Concentración y presentación.",
      "comment" : "Medicamentos:6: Fuente: Condicional; tipo: Texto. Ratio de concentración por ingrediente; Medication.form 0..1 para forma; presentación comercial en IUM y datos del producto; no concatenar concentración con dosis.",
      "mustSupport" : true
    },
    {
      "id" : "Medication.ingredient.strength.numerator.value",
      "path" : "Medication.ingredient.strength.numerator.value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de medicamento representada mediante Medication.ingredient.strength.numerator.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Medication.ingredient.strength.denominator.value",
      "path" : "Medication.ingredient.strength.denominator.value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de medicamento representada mediante Medication.ingredient.strength.denominator.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Medication.batch",
      "path" : "Medication.batch",
      "short" : "Medicamento · batch",
      "definition" : "Medicamento · batch. Información de medicamento representada mediante Medication.batch.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
