# Modalidad tecnológica de oferta - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Modalidad tecnológica de oferta - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md)
* Examples for this Extension: [Consulta de ejemplo 1](HealthcareService-healthcare-service-ejemplo-1.md) and [Consulta de ejemplo 2](HealthcareService-healthcare-service-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-service-modality-coomeva.json)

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

Simple Extension with the type CodeableConcept: Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type CodeableConcept: Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-service-modality-coomeva.csv), [Excel](../StructureDefinition-service-modality-coomeva.xlsx), [Schematron](../StructureDefinition-service-modality-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "service-modality-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva",
  "version" : "0.1.0",
  "name" : "ServiceModalityCoomeva",
  "title" : "Modalidad tecnológica de oferta - Coomeva",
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
  "description" : "Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nModalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.",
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
      "short" : "Modalidad tecnológica de oferta - Coomeva",
      "definition" : "Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Modalidad tecnológica de oferta",
      "definition" : "Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.",
      "comment" : "Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.",
      "min" : 1,
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianTechModalityCodes"
      }
    }]
  }
}

```
