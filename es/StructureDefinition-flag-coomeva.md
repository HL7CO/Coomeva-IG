# Indicador persistente - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Indicador persistente - Coomeva 

**Usages:**

* Examples for this Profile: [Flag/flag-ejemplo-1](Flag-flag-ejemplo-1.md) and [Flag/flag-ejemplo-2](Flag-flag-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-flag-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Flag](http://hl7.org/fhir/R4/flag.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Flag](http://hl7.org/fhir/R4/flag.html) .

** Summary **

Must-Support: 7 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Flag](http://hl7.org/fhir/R4/flag.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Flag](http://hl7.org/fhir/R4/flag.html) .

** Summary **

Must-Support: 7 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-flag-coomeva.csv), [Excel](../StructureDefinition-flag-coomeva.xlsx), [Schematron](../StructureDefinition-flag-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "flag-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/flag-coomeva",
  "version" : "0.1.0",
  "name" : "FlagCoomeva",
  "title" : "Indicador persistente - Coomeva",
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
  "description" : "Señal persistente asociada al paciente; se diferencia de un evento puntual de alerta.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSeñal persistente asociada al paciente; se diferencia de un evento puntual de alerta.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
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
  "type" : "Flag",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Flag",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Flag",
      "path" : "Flag"
    },
    {
      "id" : "Flag.status",
      "path" : "Flag.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de indicador persistente representada mediante Flag.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Flag.category",
      "path" : "Flag.category",
      "short" : "Categoría funcional",
      "definition" : "Categoría funcional. Información de indicador persistente representada mediante Flag.category.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Flag.code",
      "path" : "Flag.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de indicador persistente representada mediante Flag.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Flag.subject",
      "path" : "Flag.subject",
      "short" : "Paciente al que corresponde la información",
      "definition" : "Paciente al que corresponde la información. Información de indicador persistente representada mediante Flag.subject.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Flag.period",
      "path" : "Flag.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de indicador persistente representada mediante Flag.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/flag-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Flag.encounter",
      "path" : "Flag.encounter",
      "short" : "Indicador persistente · encounter",
      "definition" : "Indicador persistente · encounter. Información de indicador persistente representada mediante Flag.encounter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Flag.author",
      "path" : "Flag.author",
      "short" : "Indicador persistente · author",
      "definition" : "Indicador persistente · author. Información de indicador persistente representada mediante Flag.author.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
