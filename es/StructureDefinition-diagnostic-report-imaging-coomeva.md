# Informe de imágenes - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Informe de imágenes - Coomeva 

**Usages:**

* Examples for this Profile: [DiagnosticReport/diagnostic-report-imaging-ejemplo-1](DiagnosticReport-diagnostic-report-imaging-ejemplo-1.md) and [DiagnosticReport/diagnostic-report-imaging-ejemplo-2](DiagnosticReport-diagnostic-report-imaging-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-diagnostic-report-imaging-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReportCoomeva](StructureDefinition-diagnostic-report-coomeva.md) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReportCoomeva](StructureDefinition-diagnostic-report-coomeva.md) .

** Summary **

Must-Support: 2 elements

**Structures**

This structure refers to these other structures:

* [Estudio de imágenes - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva)](StructureDefinition-imaging-study-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [DiagnosticReportCoomeva](StructureDefinition-diagnostic-report-coomeva.md) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [DiagnosticReportCoomeva](StructureDefinition-diagnostic-report-coomeva.md) .

** Summary **

Must-Support: 2 elements

**Structures**

This structure refers to these other structures:

* [Estudio de imágenes - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva)](StructureDefinition-imaging-study-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-diagnostic-report-imaging-coomeva.csv), [Excel](../StructureDefinition-diagnostic-report-imaging-coomeva.xlsx), [Schematron](../StructureDefinition-diagnostic-report-imaging-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "diagnostic-report-imaging-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-imaging-coomeva",
  "version" : "0.1.0",
  "name" : "DiagnosticReportImagingCoomeva",
  "title" : "Informe de imágenes - Coomeva",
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
  "description" : "Informe radiológico con estudio de imagen, hallazgos y conclusión; no convierte impresión radiológica en diagnóstico confirmado.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nInforme radiológico con estudio de imagen, hallazgos y conclusión; no convierte impresión radiológica en diagnóstico confirmado.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "DiagnosticReport",
  "baseDefinition" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DiagnosticReport",
      "path" : "DiagnosticReport"
    },
    {
      "id" : "DiagnosticReport.status",
      "path" : "DiagnosticReport.status",
      "short" : "Preliminar, final, corregido",
      "definition" : "Preliminar, final, corregido.",
      "comment" : "Imagenes:7: Fuente: Obligatorio; tipo: Lista. Preliminary/final/corrected; ImagingStudy.status distinto (available etc.), no copiarlo. Terminología: REPORTSTATUS."
    },
    {
      "id" : "DiagnosticReport.category",
      "path" : "DiagnosticReport.category",
      "definition" : "Categoría funcional. Información de informe de imágenes representada mediante DiagnosticReport.category.",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "imaging"
        }]
      }
    },
    {
      "id" : "DiagnosticReport.result",
      "path" : "DiagnosticReport.result",
      "short" : "Informe de imágenes · result",
      "definition" : "Informe de imágenes · result. Información de informe de imágenes representada mediante DiagnosticReport.result.",
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.imagingStudy",
      "path" : "DiagnosticReport.imagingStudy",
      "short" : "Informe de imágenes · imagingStudy",
      "definition" : "Informe de imágenes · imagingStudy. Información de informe de imágenes representada mediante DiagnosticReport.imagingStudy.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "DiagnosticReport.presentedForm",
      "path" : "DiagnosticReport.presentedForm",
      "short" : "Informe de imágenes · presentedForm",
      "definition" : "Informe de imágenes · presentedForm. Información de informe de imágenes representada mediante DiagnosticReport.presentedForm."
    }]
  }
}

```
