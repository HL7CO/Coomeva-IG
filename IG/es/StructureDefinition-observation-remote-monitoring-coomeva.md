# Monitoreo remoto - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Monitoreo remoto - Coomeva 

**Usages:**

* Refer to this Profile: [Alerta clínica - Coomeva](StructureDefinition-detected-issue-coomeva.md)
* Examples for this Profile: [Observation/observation-remote-monitoring-ejemplo-1](Observation-observation-remote-monitoring-ejemplo-1.md) and [Observation/observation-remote-monitoring-ejemplo-2](Observation-observation-remote-monitoring-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-observation-remote-monitoring-coomeva.json)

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

Mandatory: 3 elements(6 nested mandatory elements)
 Must-Support: 3 elements

**Structures**

This structure refers to these other structures:

* [Dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva)](StructureDefinition-device-coomeva.md)
* [Métrica de dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva)](StructureDefinition-device-metric-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva](StructureDefinition-measurement-quality-coomeva.md)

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

Mandatory: 3 elements(6 nested mandatory elements)
 Must-Support: 3 elements

**Structures**

This structure refers to these other structures:

* [Dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva)](StructureDefinition-device-coomeva.md)
* [Métrica de dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva)](StructureDefinition-device-metric-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva](StructureDefinition-measurement-quality-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Observation.effective[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-observation-remote-monitoring-coomeva.csv), [Excel](../StructureDefinition-observation-remote-monitoring-coomeva.xlsx), [Schematron](../StructureDefinition-observation-remote-monitoring-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "observation-remote-monitoring-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva",
  "version" : "0.1.0",
  "name" : "ObservationRemoteMonitoringCoomeva",
  "title" : "Monitoreo remoto - Coomeva",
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
  "description" : "Medición remota con tiempo real, dispositivo y calidad técnica cuando se conocen. La presión arterial se representa con componentes.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nMedición remota con tiempo real, dispositivo y calidad técnica cuando se conocen. La presión arterial se representa con componentes.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"
      },
      {
        "key" : "coo-blood-pressure",
        "severity" : "error",
        "human" : "La presión arterial incluye componentes sistólico y diastólico, con valor o motivo de ausencia.",
        "expression" : "code.coding.where(system = 'http://loinc.org' and code = '85354-9').exists() implies (component.where(code.coding.where(system = 'http://loinc.org' and code = '8480-6').exists()).where(value.exists() or dataAbsentReason.exists()).exists() and component.where(code.coding.where(system = 'http://loinc.org' and code = '8462-4').exists()).where(value.exists() or dataAbsentReason.exists()).exists())",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"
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
      "definition" : "Información complementaria definida por extensión. Información de monitoreo remoto representada mediante Observation.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Observation.extension:technicalQuality",
      "path" : "Observation.extension",
      "sliceName" : "technicalQuality",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Observation.extension:technicalQuality.value[x]",
      "path" : "Observation.extension.value[x]",
      "short" : "Indicador de calidad técnica del dato",
      "definition" : "Indicador de calidad técnica del dato.",
      "comment" : "Monitoreo_Remoto:8: Fuente: Condicional; tipo: Lista. Extensión candidata de calidad técnica o Observation.component sólo si métrica medida; no confundir status, interpretation clínica ni dataAbsentReason; conservar motivo y origen de evaluación. Terminología: QUALITY."
    },
    {
      "id" : "Observation.identifier",
      "path" : "Observation.identifier",
      "definition" : "Identificadores de negocio. Información de monitoreo remoto representada mediante Observation.identifier.",
      "min" : 1
    },
    {
      "id" : "Observation.identifier.system",
      "path" : "Observation.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de monitoreo remoto representada mediante Observation.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.identifier.value",
      "path" : "Observation.identifier.value",
      "short" : "Identificador de medición remota",
      "definition" : "Identificador de medición remota.",
      "comment" : "Monitoreo_Remoto:1: Fuente: Obligatorio; tipo: Texto. Identificador de medición de origen, distinto de id REST; idempotencia por system+value.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "short" : "PA, FC, SpO2, glucosa, peso, temperatura u otra",
      "definition" : "PA, FC, SpO2, glucosa, peso, temperatura u otra.",
      "comment" : "Monitoreo_Remoto:3: Fuente: Obligatorio; tipo: Código. Código de variable LOINC, perfiles R4 vital signs cuando aplicables; glucosa puede requerir contexto de muestra/método; presión arterial panel con componentes. Terminología: VITALS, LOINC.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/remote-measurement-coomeva-vs"
      }
    },
    {
      "id" : "Observation.subject",
      "path" : "Observation.subject",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Monitoreo_Remoto:2: Fuente: Obligatorio; tipo: Referencia. Paciente al que corresponde medición; verificar asignación de dispositivo en fecha efectiva."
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
      "short" : "Momento real de medición",
      "definition" : "Momento real de medición.",
      "comment" : "Monitoreo_Remoto:4: Fuente: Obligatorio; tipo: Fecha-hora. Tiempo real de medición con zona horaria; issued puede ser fecha de recepción/emisión; preservar diferencia.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Observation.value[x]",
      "path" : "Observation.value[x]",
      "short" : "Valor medido",
      "definition" : "Valor medido.",
      "comment" : "Monitoreo_Remoto:5: Fuente: Obligatorio; tipo: Decimal/Texto. Quantity o choice pertinente; PA sistólica/diastólica en component.value.ofType(Quantity) (por componente 0..1), no string con dos valores; dataAbsentReason cuando sin dato. Terminología: VITALS, UCUM."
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
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de monitoreo remoto representada mediante Observation.valueQuantity.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Observation.value[x]:valueQuantity.unit",
      "path" : "Observation.value[x].unit",
      "short" : "Unidad de medida",
      "definition" : "Unidad de medida.",
      "comment" : "Monitoreo_Remoto:6: Fuente: Condicional; tipo: Texto. Unidad display + system/code; para PA unidad en cada componente; validar consistencia fisiológica y unidades. Terminología: UCUM."
    },
    {
      "id" : "Observation.value[x]:valueQuantity.system",
      "path" : "Observation.value[x].system",
      "definition" : "Sistema de identificación o codificación. Información de monitoreo remoto representada mediante Observation.valueQuantity.system.",
      "min" : 1
    },
    {
      "id" : "Observation.value[x]:valueQuantity.code",
      "path" : "Observation.value[x].code",
      "definition" : "Concepto codificado. Información de monitoreo remoto representada mediante Observation.valueQuantity.code.",
      "min" : 1
    },
    {
      "id" : "Observation.device",
      "path" : "Observation.device",
      "short" : "Dispositivo que genera el dato",
      "definition" : "Dispositivo que genera el dato.",
      "comment" : "Monitoreo_Remoto:7: Fuente: Condicional; tipo: Referencia. Reference Device o DeviceMetric; registrar identificador, fabricante/modelo si disponible; no inferir precisión.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva"]
      }]
    },
    {
      "id" : "Observation.component.value[x]:valueQuantity",
      "path" : "Observation.component.value[x]",
      "sliceName" : "valueQuantity",
      "type" : [{
        "code" : "Quantity"
      }]
    },
    {
      "id" : "Observation.component.value[x]:valueQuantity.value",
      "path" : "Observation.component.value[x].value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de monitoreo remoto representada mediante Observation.component.valueQuantity.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Observation.component.value[x]:valueQuantity.system",
      "path" : "Observation.component.value[x].system",
      "definition" : "Sistema de identificación o codificación. Información de monitoreo remoto representada mediante Observation.component.valueQuantity.system.",
      "min" : 1
    },
    {
      "id" : "Observation.component.value[x]:valueQuantity.code",
      "path" : "Observation.component.value[x].code",
      "definition" : "Concepto codificado. Información de monitoreo remoto representada mediante Observation.component.valueQuantity.code.",
      "min" : 1
    }]
  }
}

```
