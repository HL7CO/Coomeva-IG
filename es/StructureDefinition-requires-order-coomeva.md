# Requiere orden clínica - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Requiere orden clínica - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md)
* Examples for this Extension: [Consulta de ejemplo 1](HealthcareService-healthcare-service-ejemplo-1.md) and [Consulta de ejemplo 2](HealthcareService-healthcare-service-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-requires-order-coomeva.json)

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

Simple Extension with the type boolean: Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

 **Vista de definición completa (snapshot)** 

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type boolean: Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-requires-order-coomeva.csv), [Excel](../StructureDefinition-requires-order-coomeva.xlsx), [Schematron](../StructureDefinition-requires-order-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "requires-order-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva",
  "version" : "0.1.0",
  "name" : "RequiresOrderCoomeva",
  "title" : "Requiere orden clínica - Coomeva",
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
  "description" : "Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nRequiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.",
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
    "expression" : "HealthcareService"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Requiere orden clínica - Coomeva",
      "definition" : "Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Requiere orden clínica",
      "definition" : "Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.",
      "comment" : "Regla de acceso a la oferta; no acredita que exista una orden individual.",
      "min" : 1,
      "type" : [{
        "code" : "boolean"
      }]
    }]
  }
}

```
