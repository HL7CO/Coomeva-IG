# Extension: MothersFamilyName - Guía de Implementación Coomeva v0.1.0

## Extensión: Extension: MothersFamilyName 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Paciente - Coomeva](StructureDefinition-patient-coomeva.md) and [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)
* Examples for this Extension: [Patient/patient-ejemplo-1](Patient-patient-ejemplo-1.md), [Patient/patient-ejemplo-2](Patient-patient-ejemplo-2.md), [Practitioner/practitioner-ejemplo-1](Practitioner-practitioner-ejemplo-1.md) and [Practitioner/practitioner-ejemplo-2](Practitioner-practitioner-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-ExtensionMothersFamilyName.json)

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

Simple Extension with the type string: The extension used in the HumanName.family element to record the person's second (or mother's) family name..

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

 **Vista de definición completa (snapshot)** 

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type string: The extension used in the HumanName.family element to record the person's second (or mother's) family name..

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-ExtensionMothersFamilyName.csv), [Excel](../StructureDefinition-ExtensionMothersFamilyName.xlsx), [Schematron](../StructureDefinition-ExtensionMothersFamilyName.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "ExtensionMothersFamilyName",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName",
  "version" : "0.1.0",
  "name" : "ExtensionMothersFamilyName",
  "title" : "Extension: MothersFamilyName",
  "status" : "active",
  "date" : "2025-12-29",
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
  "description" : "The extension used in the HumanName.family element to record the person's second (or mother's) family name..",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "copyright" : "Ministerio de Salud y Protección Social, CC BY-NC-SA 4.0, 2025+",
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
    "expression" : "HumanName.family"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Second family name",
      "definition" : "The extension used in the HumanName.family element to record the person's second (or mother's) family name.",
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.id",
      "path" : "Extension.id",
      "patternString" : "ExtensionMothersFamilyName"
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "min" : 1,
      "type" : [{
        "code" : "string"
      }]
    }]
  }
}

```
