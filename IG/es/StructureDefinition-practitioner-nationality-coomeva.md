# Nacionalidad del profesional - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Nacionalidad del profesional - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)
* Examples for this Extension: [Practitioner/practitioner-ejemplo-1](Practitioner-practitioner-ejemplo-1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-practitioner-nationality-coomeva.json)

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

Simple Extension with the type Coding: Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type Coding: Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-practitioner-nationality-coomeva.csv), [Excel](../StructureDefinition-practitioner-nationality-coomeva.xlsx), [Schematron](../StructureDefinition-practitioner-nationality-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "practitioner-nationality-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva",
  "version" : "0.1.0",
  "name" : "PractitionerNationalityCoomeva",
  "title" : "Nacionalidad del profesional - Coomeva",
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
  "description" : "Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nNacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.",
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
    "expression" : "Practitioner"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Nacionalidad del profesional - Coomeva",
      "definition" : "Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Nacionalidad del profesional",
      "definition" : "Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.",
      "comment" : "La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.",
      "min" : 1,
      "type" : [{
        "code" : "Coding"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ISO31661N"
      }
    }]
  }
}

```
