# Métrica de dispositivo - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Métrica de dispositivo - Coomeva 

**Usages:**

* Refer to this Profile: [Monitoreo remoto - Coomeva](StructureDefinition-observation-remote-monitoring-coomeva.md)
* Examples for this Profile: [DeviceMetric/device-metric-ejemplo-1](DeviceMetric-device-metric-ejemplo-1.md) and [DeviceMetric/device-metric-ejemplo-2](DeviceMetric-device-metric-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-device-metric-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DeviceMetric](http://hl7.org/fhir/R4/devicemetric.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DeviceMetric](http://hl7.org/fhir/R4/devicemetric.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 7 elements

**Structures**

This structure refers to these other structures:

* [Dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva)](StructureDefinition-device-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [DeviceMetric](http://hl7.org/fhir/R4/devicemetric.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DeviceMetric](http://hl7.org/fhir/R4/devicemetric.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 7 elements

**Structures**

This structure refers to these other structures:

* [Dispositivo - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva)](StructureDefinition-device-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-device-metric-coomeva.csv), [Excel](../StructureDefinition-device-metric-coomeva.xlsx), [Schematron](../StructureDefinition-device-metric-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "device-metric-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva",
  "version" : "0.1.0",
  "name" : "DeviceMetricCoomeva",
  "title" : "Métrica de dispositivo - Coomeva",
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
  "description" : "Canal o capacidad de medición de un equipo; no representa calidad de una observación individual.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCanal o capacidad de medición de un equipo; no representa calidad de una observación individual.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "DeviceMetric",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/DeviceMetric",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DeviceMetric",
      "path" : "DeviceMetric"
    },
    {
      "id" : "DeviceMetric.identifier",
      "path" : "DeviceMetric.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de métrica de dispositivo representada mediante DeviceMetric.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.type",
      "path" : "DeviceMetric.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de métrica de dispositivo representada mediante DeviceMetric.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.unit",
      "path" : "DeviceMetric.unit",
      "short" : "Unidad legible",
      "definition" : "Unidad legible. Información de métrica de dispositivo representada mediante DeviceMetric.unit.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.source",
      "path" : "DeviceMetric.source",
      "short" : "Fuente de la información",
      "definition" : "Fuente de la información. Información de métrica de dispositivo representada mediante DeviceMetric.source.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.operationalStatus",
      "path" : "DeviceMetric.operationalStatus",
      "short" : "Métrica de dispositivo · operationalStatus",
      "definition" : "Métrica de dispositivo · operationalStatus. Información de métrica de dispositivo representada mediante DeviceMetric.operationalStatus.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.category",
      "path" : "DeviceMetric.category",
      "short" : "Categoría funcional",
      "definition" : "Categoría funcional. Información de métrica de dispositivo representada mediante DeviceMetric.category.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "DeviceMetric.calibration",
      "path" : "DeviceMetric.calibration",
      "short" : "Métrica de dispositivo · calibration",
      "definition" : "Métrica de dispositivo · calibration. Información de métrica de dispositivo representada mediante DeviceMetric.calibration.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
