# Calidad técnica del resultado - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Calidad técnica del resultado - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Monitoreo remoto - Coomeva](StructureDefinition-observation-remote-monitoring-coomeva.md)
* Examples for this Extension: [Observation/observation-remote-monitoring-ejemplo-1](Observation-observation-remote-monitoring-ejemplo-1.md) and [Observation/observation-remote-monitoring-ejemplo-2](Observation-observation-remote-monitoring-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-measurement-quality-coomeva.json)

### Vistas formales del contenido de la extensión

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type CodeableConcept: Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type CodeableConcept: Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-measurement-quality-coomeva.csv), [Excel](../StructureDefinition-measurement-quality-coomeva.xlsx), [Schematron](../StructureDefinition-measurement-quality-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "measurement-quality-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva",
  "version" : "0.1.0",
  "name" : "MeasurementQualityCoomeva",
  "title" : "Calidad técnica del resultado - Coomeva",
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
  "description" : "Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCalidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [{
    "type" : "element",
    "expression" : "Observation"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Calidad técnica del resultado - Coomeva",
      "definition" : "Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/measurement-quality-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Calidad técnica del resultado",
      "definition" : "Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.",
      "comment" : "Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.",
      "min" : 1,
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/measurement-quality-coomeva"
      }
    }]
  }
}

```
