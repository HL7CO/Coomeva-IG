# Versión de la regla de puntuación - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Versión de la regla de puntuación - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Puntaje de instrumento PROM - Coomeva](StructureDefinition-observation-promcoomeva.md)
* Examples for this Extension: [Observation/observation-promcoomeva-ejemplo-1](Observation-observation-promcoomeva-ejemplo-1.md) and [Observation/observation-promcoomeva-ejemplo-2](Observation-observation-promcoomeva-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-promalgorithm-coomeva.json)

### Vistas formales del contenido de la extensión

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type string: Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

 **Vista de definición completa (snapshot)** 

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type string: Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-promalgorithm-coomeva.csv), [Excel](../StructureDefinition-promalgorithm-coomeva.xlsx), [Schematron](../StructureDefinition-promalgorithm-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "promalgorithm-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva",
  "version" : "0.1.0",
  "name" : "PROMAlgorithmCoomeva",
  "title" : "Versión de la regla de puntuación - Coomeva",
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
  "description" : "Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nVersión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.",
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
      "short" : "Versión de la regla de puntuación - Coomeva",
      "definition" : "Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/promalgorithm-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Versión de la regla de puntuación",
      "definition" : "Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.",
      "comment" : "Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.",
      "min" : 1,
      "type" : [{
        "code" : "string"
      }]
    }]
  }
}

```
