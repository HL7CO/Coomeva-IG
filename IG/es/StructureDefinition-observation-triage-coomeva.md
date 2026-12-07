# Clasificación de triage - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Clasificación de triage - Coomeva 

**Usages:**

* Examples for this Profile: [Observation/observation-triage-ejemplo-1](Observation-observation-triage-ejemplo-1.md) and [Observation/observation-triage-ejemplo-2](Observation-observation-triage-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-observation-triage-coomeva.json)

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

Mandatory: 1 element

**Structures**

This structure refers to these other structures:

* [Encuentro de urgencias - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-emergency-coomeva)](StructureDefinition-encounter-emergency-coomeva.md)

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

Mandatory: 1 element

**Structures**

This structure refers to these other structures:

* [Encuentro de urgencias - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-emergency-coomeva)](StructureDefinition-encounter-emergency-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-observation-triage-coomeva.csv), [Excel](../StructureDefinition-observation-triage-coomeva.xlsx), [Schematron](../StructureDefinition-observation-triage-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "observation-triage-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-triage-coomeva",
  "version" : "0.1.0",
  "name" : "ObservationTriageCoomeva",
  "title" : "Clasificación de triage - Coomeva",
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
  "description" : "Clasificación de urgencias con el código de observación y las clases nacionales de RDA; preserva estado operacional.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nClasificación de urgencias con el código de observación y las clases nacionales de RDA; preserva estado operacional.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-triage-coomeva"
      }]
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "definition" : "Concepto codificado. Información de clasificación de triage representada mediante Observation.code.",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://snomed.info/sct",
          "code" : "225390008"
        }]
      }
    },
    {
      "id" : "Observation.encounter",
      "path" : "Observation.encounter",
      "short" : "Clasificación de triage · encounter",
      "definition" : "Clasificación de triage · encounter. Información de clasificación de triage representada mediante Observation.encounter.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-emergency-coomeva"]
      }]
    },
    {
      "id" : "Observation.value[x]",
      "path" : "Observation.value[x]",
      "definition" : "Resultado observado. Información de clasificación de triage representada mediante Observation.value[x].",
      "type" : [{
        "code" : "CodeableConcept"
      }]
    },
    {
      "id" : "Observation.value[x]:valueCodeableConcept",
      "path" : "Observation.value[x]",
      "sliceName" : "valueCodeableConcept",
      "short" : "Clasificación de triage si aplica",
      "definition" : "Clasificación de triage si aplica.",
      "comment" : "Urg_Hospitalizacion:6: Fuente: Condicional; tipo: Lista/código. ObservationTriageRDA; subject, encounter, code fijo del perfil y effective; no usar prioridad de orden como triage. Terminología: TRIAGE.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ClaseTriageCodigos"
      }
    }]
  }
}

```
