# Hábitos y estilo de vida - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Hábitos y estilo de vida - Coomeva 

**Usages:**

* Examples for this Profile: [Observation/observation-lifestyle-ejemplo-1](Observation-observation-lifestyle-ejemplo-1.md) and [Observation/observation-lifestyle-ejemplo-2](Observation-observation-lifestyle-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-observation-lifestyle-coomeva.json)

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

Mandatory: 3 elements
 Must-Support: 2 elements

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

Mandatory: 3 elements
 Must-Support: 2 elements

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Observation.effective[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-observation-lifestyle-coomeva.csv), [Excel](../StructureDefinition-observation-lifestyle-coomeva.xlsx), [Schematron](../StructureDefinition-observation-lifestyle-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "observation-lifestyle-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-lifestyle-coomeva",
  "version" : "0.1.0",
  "name" : "ObservationLifestyleCoomeva",
  "title" : "Hábitos y estilo de vida - Coomeva",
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
  "description" : "Observación atómica de hábitos o agrupador de observaciones; separa duración, frecuencia, calidad y puntajes.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nObservación atómica de hábitos o agrupador de observaciones; separa duración, frecuencia, calidad y puntajes.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
        "key" : "coo-result",
        "severity" : "error",
        "human" : "Debe existir un resultado, componentes, miembros o una razón de ausencia.",
        "expression" : "value.exists() or component.exists() or hasMember.exists() or dataAbsentReason.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-lifestyle-coomeva"
      }]
    },
    {
      "id" : "Observation.identifier",
      "path" : "Observation.identifier",
      "definition" : "Identificadores de negocio. Información de hábitos y estilo de vida representada mediante Observation.identifier.",
      "min" : 1
    },
    {
      "id" : "Observation.identifier.system",
      "path" : "Observation.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de hábitos y estilo de vida representada mediante Observation.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.identifier.value",
      "path" : "Observation.identifier.value",
      "short" : "Identificador de evaluación de hábitos",
      "definition" : "Identificador de evaluación de hábitos.",
      "comment" : "Estilo_Vida:1: Fuente: Obligatorio; tipo: Texto. ID de evaluación agrupadora; Observation.hasMember enlaza observaciones atómicas; evitar reutilizar mismo ID de instancia para todos los hábitos.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.category",
      "path" : "Observation.category",
      "definition" : "Categoría funcional. Información de hábitos y estilo de vida representada mediante Observation.category.",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "social-history"
        }]
      }
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "definition" : "Concepto codificado. Información de hábitos y estilo de vida representada mediante Observation.code.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/lifestyle-observation-coomeva-vs"
      }
    },
    {
      "id" : "Observation.subject",
      "path" : "Observation.subject",
      "short" : "Paciente evaluado",
      "definition" : "Paciente evaluado.",
      "comment" : "Estilo_Vida:2: Fuente: Obligatorio; tipo: Referencia. Paciente; conservar subject en cada observación atómica."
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
      "short" : "Fecha de actualización",
      "definition" : "Fecha de actualización.",
      "comment" : "Estilo_Vida:3: Fuente: Obligatorio; tipo: Fecha. Fecha de evaluación/actualización de hábitos; periodo si medición retrospectiva.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Observation.value[x]:valueQuantity",
      "path" : "Observation.value[x]",
      "sliceName" : "valueQuantity",
      "short" : "Frecuencia/minutos/semana / Duración/calidad del sueño / Medición de estrés o bienestar",
      "definition" : "Frecuencia/minutos/semana. Duración/calidad del sueño. Medición de estrés o bienestar.",
      "comment" : "Estilo_Vida:6: Fuente: Condicional; tipo: Texto/Decimal. Minutos/semana u otra unidad explícita; si categórico CodeableConcept, no mezclar duración con frecuencia; una observación por métrica. Terminología: ACTIVITY, UCUM. Estilo_Vida:8: Fuente: Condicional; tipo: Texto/Decimal. Duración y calidad son conceptos distintos; horas como Quantity y calidad como CodeableConcept/score en otra Observation; no combinar. Terminología: SLEEP, UCUM. Estilo_Vida:9: Fuente: Condicional; tipo: Texto/escala. Puntaje de escala validada o CodeableConcept/string cuando categórico; especificar instrumento, versión y fecha. Terminología: STRESS, PROM.",
      "type" : [{
        "code" : "Quantity"
      }]
    },
    {
      "id" : "Observation.value[x]:valueCodeableConcept",
      "path" : "Observation.value[x]",
      "sliceName" : "valueCodeableConcept",
      "short" : "Estado de consumo de tabaco / Patrón de consumo / Caracterización nutricional relevante",
      "definition" : "Estado de consumo de tabaco. Patrón de consumo. Caracterización nutricional relevante.",
      "comment" : "Estilo_Vida:4: Fuente: Condicional; tipo: Texto/código. Código de pregunta/estado tabaco en Observation.code; valor codificado SNOMED/LOINC answer list; separar intensidad/paquetes-año. Terminología: SMOKING. Estilo_Vida:5: Fuente: Condicional; tipo: Texto/código. Patrón categórico; cantidad/frecuencia en observaciones Quantity separadas; instrumento AUDIT si se captura puntaje. Terminología: ALCOHOL. Estilo_Vida:7: Fuente: Condicional; tipo: Texto/código. Patrón alimentario codificado; texto cuando no exista código; no confundir con diagnóstico nutricional. Terminología: DIET.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "CodeableConcept"
      }]
    }]
  }
}

```
