# Extension: DivipolaMunicipality - Guía de Implementación Coomeva v0.1.0

## Extensión: Extension: DivipolaMunicipality 

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [Sede - Coomeva](StructureDefinition-location-coomeva.md), [Organización pagadora - Coomeva](StructureDefinition-organization-payer-coomeva.md), [Organización prestadora - Coomeva](StructureDefinition-organization-provider-coomeva.md), [Paciente - Coomeva](StructureDefinition-patient-coomeva.md) and [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)
* Examples for this Extension: [Patient/patient-ejemplo-1](Patient-patient-ejemplo-1.md) and [Practitioner/practitioner-ejemplo-1](Practitioner-practitioner-ejemplo-1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-ExtensionDivipolaMunicipality.json)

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

Simple Extension with the type Coding: Extension used in the Address.city element to register the DIVIPOLA code of the municipality.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista diferencial** 

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) .

** Summary **

Simple Extension with the type Coding: Extension used in the Address.city element to register the DIVIPOLA code of the municipality.

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-ExtensionDivipolaMunicipality.csv), [Excel](../StructureDefinition-ExtensionDivipolaMunicipality.xlsx), [Schematron](../StructureDefinition-ExtensionDivipolaMunicipality.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "ExtensionDivipolaMunicipality",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality",
  "version" : "0.1.0",
  "name" : "ExtensionDivipolaMunicipality",
  "title" : "Extension: DivipolaMunicipality",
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
  "description" : "Extension used in the Address.city element to register the DIVIPOLA code of the municipality.",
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
    "expression" : "Address.city"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "definition" : "Extension used in the Address.city element to register the DIVIPOLA code of the municipality.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "min" : 1,
      "type" : [{
        "code" : "Coding"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/DIVIPOLAmunicipalities"
      }
    },
    {
      "id" : "Extension.value[x].system",
      "path" : "Extension.value[x].system",
      "min" : 1,
      "fixedUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/DIVIPOLA"
    },
    {
      "id" : "Extension.value[x].version",
      "path" : "Extension.value[x].version",
      "max" : "0"
    },
    {
      "id" : "Extension.value[x].code",
      "path" : "Extension.value[x].code",
      "min" : 1
    },
    {
      "id" : "Extension.value[x].userSelected",
      "path" : "Extension.value[x].userSelected",
      "max" : "0"
    }]
  }
}

```
