# Puntaje de instrumento PROM - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Puntaje de instrumento PROM - Coomeva 

**Usages:**

* Examples for this Profile: [Observation/observation-promcoomeva-ejemplo-1](Observation-observation-promcoomeva-ejemplo-1.md) and [Observation/observation-promcoomeva-ejemplo-2](Observation-observation-promcoomeva-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-observation-promcoomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

** Summary **

Mandatory: 5 elements
 Must-Support: 3 elements

**Structures**

This structure refers to these other structures:

* [Respuestas de evaluación - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva)](StructureDefinition-questionnaire-response-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva](StructureDefinition-promalgorithm-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Observation.effective[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

** Summary **

Mandatory: 5 elements
 Must-Support: 3 elements

**Structures**

This structure refers to these other structures:

* [Respuestas de evaluación - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva)](StructureDefinition-questionnaire-response-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva](StructureDefinition-promalgorithm-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Observation.effective[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-observation-promcoomeva.csv), [Excel](../StructureDefinition-observation-promcoomeva.xlsx), [Schematron](../StructureDefinition-observation-promcoomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "observation-promcoomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva",
  "version" : "0.1.0",
  "name" : "ObservationPROMCoomeva",
  "title" : "Puntaje de instrumento PROM - Coomeva",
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
  "description" : "Puntaje de instrumento con versión, fecha y algoritmo explícitos. No permite inferir respuestas individuales desde un total.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nPuntaje de instrumento con versión, fecha y algoritmo explícitos. No permite inferir respuestas individuales desde un total.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "Observation",
  "baseDefinition" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Observation",
      "path" : "Observation",
      "constraint" : [{
        "key" : "coo-prompt-version",
        "severity" : "error",
        "human" : "El puntaje identifica la versión del instrumento en al menos una codificación.",
        "expression" : "code.coding.where(version.exists()).exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva"
      },
      {
        "key" : "coo-result",
        "severity" : "error",
        "human" : "Debe existir un resultado, componentes, miembros o una razón de ausencia.",
        "expression" : "value.exists() or component.exists() or hasMember.exists() or dataAbsentReason.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva"
      }]
    },
    {
      "id" : "Observation.extension",
      "path" : "Observation.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de puntaje de instrumento prom representada mediante Observation.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Observation.extension:scoringAlgorithm",
      "path" : "Observation.extension",
      "sliceName" : "scoringAlgorithm",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Observation.identifier",
      "path" : "Observation.identifier",
      "definition" : "Identificadores de negocio. Información de puntaje de instrumento prom representada mediante Observation.identifier.",
      "min" : 1
    },
    {
      "id" : "Observation.identifier.system",
      "path" : "Observation.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de puntaje de instrumento prom representada mediante Observation.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.identifier.value",
      "path" : "Observation.identifier.value",
      "short" : "Identificador de la escala/cuestionario",
      "definition" : "Identificador de la escala/cuestionario.",
      "comment" : "Escalas_PROMs:1: Fuente: Obligatorio; tipo: Texto. ID de evaluación/puntaje; QuestionnaireResponse.identifier 0..1 para respuestas completas, con referencia derivada desde Observation.derivedFrom.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "short" : "Nombre/código de escala o PROM",
      "definition" : "Nombre/código de escala o PROM.",
      "comment" : "Escalas_PROMs:3: Fuente: Obligatorio; tipo: Texto/código. Código de instrumento/puntaje (LOINC si disponible) con versión; QuestionnaireResponse.questionnaire canonical si se conoce formulario; distinguir instrumento y subescala. Terminología: PROM.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/promscore-coomeva-vs"
      }
    },
    {
      "id" : "Observation.subject",
      "path" : "Observation.subject",
      "short" : "Paciente evaluado",
      "definition" : "Paciente evaluado.",
      "comment" : "Escalas_PROMs:2: Fuente: Obligatorio; tipo: Referencia. Paciente evaluado; proponer obligatorio; QuestionnaireResponse.subject si se capturan ítems."
    },
    {
      "id" : "Observation.effective[x]",
      "path" : "Observation.effective[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Observation.effective[x]:effectiveDateTime",
      "path" : "Observation.effective[x]",
      "sliceName" : "effectiveDateTime",
      "short" : "Fecha de aplicación",
      "definition" : "Fecha de aplicación.",
      "comment" : "Escalas_PROMs:4: Fuente: Obligatorio; tipo: Fecha-hora. Fecha aplicación; QuestionnaireResponse.authored si registro de respuestas; no asumir coincide con issued.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Observation.performer",
      "path" : "Observation.performer",
      "short" : "Quién aplica o registra",
      "definition" : "Quién aplica o registra.",
      "comment" : "Escalas_PROMs:7: Fuente: Condicional; tipo: Referencia. Aplicador/registrador; QuestionnaireResponse.author registra y source responde; PROM respondido por paciente no atribuir respuesta al profesional."
    },
    {
      "id" : "Observation.value[x]",
      "path" : "Observation.value[x]",
      "definition" : "Resultado observado. Información de puntaje de instrumento prom representada mediante Observation.value[x].",
      "type" : [{
        "code" : "Quantity"
      },
      {
        "code" : "integer"
      }]
    },
    {
      "id" : "Observation.value[x]:valueQuantity",
      "path" : "Observation.value[x]",
      "sliceName" : "valueQuantity",
      "type" : [{
        "code" : "Quantity"
      }]
    },
    {
      "id" : "Observation.value[x]:valueQuantity.value",
      "path" : "Observation.value[x].value",
      "short" : "Puntaje global calculado",
      "definition" : "Puntaje global calculado.",
      "comment" : "Escalas_PROMs:5: Fuente: Condicional; tipo: Decimal. Decimal puntaje; Quantity con unidad apropiada (por ejemplo código UCUM {score} según acuerdo), o integer cuando escala lo exige; conservar algoritmo y rango. Terminología: UCUM."
    },
    {
      "id" : "Observation.interpretation",
      "path" : "Observation.interpretation",
      "short" : "Interpretación del puntaje",
      "definition" : "Interpretación del puntaje.",
      "comment" : "Escalas_PROMs:6: Fuente: Condicional; tipo: Texto/código. Clasificación específica del instrumento y umbrales versionados; si clasificación es valor clínico separado usar Observation.component o nueva Observation; no forzar normal/anormal genérico. Terminología: PROMCLASS."
    },
    {
      "id" : "Observation.derivedFrom",
      "path" : "Observation.derivedFrom",
      "short" : "Puntaje de instrumento PROM · derivedFrom",
      "definition" : "Puntaje de instrumento PROM · derivedFrom. Información de puntaje de instrumento prom representada mediante Observation.derivedFrom.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva"]
      }]
    }]
  }
}

```
