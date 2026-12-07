# Instrumento de evaluación - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Instrumento de evaluación - Coomeva 

**Usages:**

* Examples for this Profile: [InstrumentoSintetico1](Questionnaire-questionnaire-ejemplo-1.md) and [InstrumentoSintetico2](Questionnaire-questionnaire-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-questionnaire-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Questionnaire](http://hl7.org/fhir/R4/questionnaire.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Questionnaire](http://hl7.org/fhir/R4/questionnaire.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 12 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Questionnaire](http://hl7.org/fhir/R4/questionnaire.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Questionnaire](http://hl7.org/fhir/R4/questionnaire.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 12 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-questionnaire-coomeva.csv), [Excel](../StructureDefinition-questionnaire-coomeva.xlsx), [Schematron](../StructureDefinition-questionnaire-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "questionnaire-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-coomeva",
  "version" : "0.1.0",
  "name" : "QuestionnaireCoomeva",
  "title" : "Instrumento de evaluación - Coomeva",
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
  "description" : "Definición versionada de instrumento, idioma y preguntas. Ejemplos sintéticos sin pretensión de instrumento clínico validado.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nDefinición versionada de instrumento, idioma y preguntas. Ejemplos sintéticos sin pretensión de instrumento clínico validado.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
    "identity" : "objimpl",
    "uri" : "http://hl7.org/fhir/object-implementation",
    "name" : "Object Implementation Information"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Questionnaire",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Questionnaire",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Questionnaire",
      "path" : "Questionnaire"
    },
    {
      "id" : "Questionnaire.url",
      "path" : "Questionnaire.url",
      "short" : "Identidad canónica del artefacto",
      "definition" : "Identidad canónica del artefacto. Información de instrumento de evaluación representada mediante Questionnaire.url.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.version",
      "path" : "Questionnaire.version",
      "short" : "Versión del artefacto o codificación",
      "definition" : "Versión del artefacto o codificación. Información de instrumento de evaluación representada mediante Questionnaire.version.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.name",
      "path" : "Questionnaire.name",
      "short" : "Nombre registrado",
      "definition" : "Nombre registrado. Información de instrumento de evaluación representada mediante Questionnaire.name.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.title",
      "path" : "Questionnaire.title",
      "short" : "Instrumento de evaluación · title",
      "definition" : "Instrumento de evaluación · title. Información de instrumento de evaluación representada mediante Questionnaire.title.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.status",
      "path" : "Questionnaire.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de instrumento de evaluación representada mediante Questionnaire.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.subjectType",
      "path" : "Questionnaire.subjectType",
      "short" : "Instrumento de evaluación · subjectType",
      "definition" : "Instrumento de evaluación · subjectType. Información de instrumento de evaluación representada mediante Questionnaire.subjectType.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.description",
      "path" : "Questionnaire.description",
      "short" : "Descripción del registro",
      "definition" : "Descripción del registro. Información de instrumento de evaluación representada mediante Questionnaire.description.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.item",
      "path" : "Questionnaire.item",
      "short" : "Elemento del instrumento o detalle del evento",
      "definition" : "Elemento del instrumento o detalle del evento. Información de instrumento de evaluación representada mediante Questionnaire.item.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.item.linkId",
      "path" : "Questionnaire.item.linkId",
      "short" : "Identificador del ítem",
      "definition" : "Identificador del ítem. Información de instrumento de evaluación representada mediante Questionnaire.item.linkId.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.item.text",
      "path" : "Questionnaire.item.text",
      "short" : "Texto original legible",
      "definition" : "Texto original legible. Información de instrumento de evaluación representada mediante Questionnaire.item.text.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.item.type",
      "path" : "Questionnaire.item.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de instrumento de evaluación representada mediante Questionnaire.item.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Questionnaire.item.required",
      "path" : "Questionnaire.item.required",
      "short" : "Elemento del instrumento o detalle del evento",
      "definition" : "Elemento del instrumento o detalle del evento. Información de instrumento de evaluación representada mediante Questionnaire.item.required.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
