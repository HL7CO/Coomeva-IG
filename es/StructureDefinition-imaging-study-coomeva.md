# Estudio de imágenes - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Estudio de imágenes - Coomeva 

**Usages:**

* Refer to this Profile: [Informe de imágenes - Coomeva](StructureDefinition-diagnostic-report-imaging-coomeva.md)
* Examples for this Profile: [ImagingStudy/imaging-study-ejemplo-1](ImagingStudy-imaging-study-ejemplo-1.md) and [ImagingStudy/imaging-study-ejemplo-2](ImagingStudy-imaging-study-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-imaging-study-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ImagingStudy](http://hl7.org/fhir/R4/imagingstudy.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ImagingStudy](http://hl7.org/fhir/R4/imagingstudy.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 15 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [ImagingStudy](http://hl7.org/fhir/R4/imagingstudy.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ImagingStudy](http://hl7.org/fhir/R4/imagingstudy.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 15 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-imaging-study-coomeva.csv), [Excel](../StructureDefinition-imaging-study-coomeva.xlsx), [Schematron](../StructureDefinition-imaging-study-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "imaging-study-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva",
  "version" : "0.1.0",
  "name" : "ImagingStudyCoomeva",
  "title" : "Estudio de imágenes - Coomeva",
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
  "description" : "Estudio de imagen existente, identificado por sistema y UID DICOM cuando disponible, con estado propio independiente del informe.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nEstudio de imagen existente, identificado por sistema y UID DICOM cuando disponible, con estado propio independiente del informe.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
    "identity" : "dicom",
    "uri" : "http://nema.org/dicom",
    "name" : "DICOM Tag Mapping"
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
  "type" : "ImagingStudy",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/ImagingStudy",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "ImagingStudy",
      "path" : "ImagingStudy"
    },
    {
      "id" : "ImagingStudy.identifier",
      "path" : "ImagingStudy.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de estudio de imágenes representada mediante ImagingStudy.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.identifier.system",
      "path" : "ImagingStudy.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de estudio de imágenes representada mediante ImagingStudy.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.identifier.value",
      "path" : "ImagingStudy.identifier.value",
      "short" : "Identificador único del estudio",
      "definition" : "Identificador único del estudio.",
      "comment" : "Imagenes:1: Fuente: Obligatorio; tipo: Texto. ID estudio; distinguir accession number, StudyInstanceUID DICOM e ID informe; DiagnosticReport.imagingStudy enlaza estudio.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.status",
      "path" : "ImagingStudy.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de estudio de imágenes representada mediante ImagingStudy.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.modality",
      "path" : "ImagingStudy.modality",
      "short" : "Estudio de imágenes · modality",
      "definition" : "Estudio de imágenes · modality. Información de estudio de imágenes representada mediante ImagingStudy.modality.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.subject",
      "path" : "ImagingStudy.subject",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Imagenes:2: Fuente: Obligatorio; tipo: Referencia. Paciente; también DiagnosticReport.subject 0..1 según relación.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.encounter",
      "path" : "ImagingStudy.encounter",
      "short" : "Consulta asociada",
      "definition" : "Consulta asociada.",
      "comment" : "Imagenes:3: Fuente: Condicional; tipo: Referencia. Consulta asociada; DiagnosticReport.encounter si informe del mismo acto.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.started",
      "path" : "ImagingStudy.started",
      "short" : "Momento de realización",
      "definition" : "Momento de realización.",
      "comment" : "Imagenes:5: Fuente: Obligatorio; tipo: Fecha-hora. Momento de inicio del estudio; DiagnosticReport.effective si tiempo clínico del informe; no fecha de emisión.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.basedOn",
      "path" : "ImagingStudy.basedOn",
      "short" : "Estudio de imágenes · basedOn",
      "definition" : "Estudio de imágenes · basedOn. Información de estudio de imágenes representada mediante ImagingStudy.basedOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.endpoint",
      "path" : "ImagingStudy.endpoint",
      "short" : "Estudio de imágenes · endpoint",
      "definition" : "Estudio de imágenes · endpoint. Información de estudio de imágenes representada mediante ImagingStudy.endpoint.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.procedureCode",
      "path" : "ImagingStudy.procedureCode",
      "short" : "Código del estudio de imagen",
      "definition" : "Código del estudio de imagen.",
      "comment" : "Imagenes:4: Fuente: Obligatorio; tipo: Texto. Código estudio como procedimiento CUPS si catálogo lo confirma; DiagnosticReport.code describe tipo de informe; no inferir DICOM modality del CUPS sin mapa. Terminología: CUPS.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/CUPSProcedureCodes"
      }
    },
    {
      "id" : "ImagingStudy.location",
      "path" : "ImagingStudy.location",
      "short" : "Lugar de realización",
      "definition" : "Lugar de realización.",
      "comment" : "Imagenes:10: Fuente: Obligatorio; tipo: Referencia. Reference Location; prestador por DiagnosticReport.performer 0..* o Encounter.serviceProvider 0..1; separar institución/sede.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.series",
      "path" : "ImagingStudy.series",
      "short" : "Estudio de imágenes · series",
      "definition" : "Estudio de imágenes · series. Información de estudio de imágenes representada mediante ImagingStudy.series.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.series.uid",
      "path" : "ImagingStudy.series.uid",
      "short" : "Estudio de imágenes · series.uid",
      "definition" : "Estudio de imágenes · series.uid. Información de estudio de imágenes representada mediante ImagingStudy.series.uid.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "ImagingStudy.series.modality",
      "path" : "ImagingStudy.series.modality",
      "short" : "Estudio de imágenes · series.modality",
      "definition" : "Estudio de imágenes · series.modality. Información de estudio de imágenes representada mediante ImagingStudy.series.modality.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
