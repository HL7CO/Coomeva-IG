# Zona territorial de la dirección - Coomeva - Guía de Implementación Coomeva v0.1.0

## Extensión: Zona territorial de la dirección - Coomeva 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Sede - Coomeva](StructureDefinition-location-coomeva.md) and [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)
* Examples for this Extension: [Practitioner/practitioner-ejemplo-1](Practitioner-practitioner-ejemplo-1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-address-zone-coomeva.json)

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

Simple Extension with the type Coding: Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type Coding: Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-address-zone-coomeva.csv), [Excel](../StructureDefinition-address-zone-coomeva.xlsx), [Schematron](../StructureDefinition-address-zone-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "address-zone-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva",
  "version" : "0.1.0",
  "name" : "AddressZoneCoomeva",
  "title" : "Zona territorial de la dirección - Coomeva",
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
  "description" : "Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nZona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.",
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
    "expression" : "Practitioner.address"
  },
  {
    "type" : "element",
    "expression" : "Location.address"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Zona territorial de la dirección - Coomeva",
      "definition" : "Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "short" : "Zona territorial de la dirección",
      "definition" : "Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.",
      "comment" : "La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.",
      "min" : 1,
      "type" : [{
        "code" : "Coding"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianResidenceZoneCodes"
      }
    }]
  }
}

```
