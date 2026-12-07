# Organización pagadora - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Organización pagadora - Coomeva 

**Usages:**

* Refer to this Profile: [Cobertura - Coomeva](StructureDefinition-coverage-coomeva.md), [Episodio de seguimiento - Coomeva](StructureDefinition-episode-of-care-coomeva.md) and [Afiliación de red - Coomeva](StructureDefinition-organization-affiliation-coomeva.md)
* Examples for this Profile: [Pagador de prueba 1](Organization-organization-payer-ejemplo-1.md) and [Pagador de prueba 2](Organization-organization-payer-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-organization-payer-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

** Summary **

Mandatory: 5 elements
 Must-Support: 13 elements

**Extensions**

This structure refers to these extensions:

* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

** Summary **

Mandatory: 5 elements
 Must-Support: 13 elements

**Extensions**

This structure refers to these extensions:

* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-organization-payer-coomeva.csv), [Excel](../StructureDefinition-organization-payer-coomeva.xlsx), [Schematron](../StructureDefinition-organization-payer-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "organization-payer-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva",
  "version" : "0.1.0",
  "name" : "OrganizationPayerCoomeva",
  "title" : "Organización pagadora - Coomeva",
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
  "description" : "Pagador de cobertura; no clasifica automáticamente a Coomeva Medicina Prepagada como EPS.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nPagador de cobertura; no clasifica automáticamente a Coomeva Medicina Prepagada como EPS.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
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
    "identity" : "servd",
    "uri" : "http://www.omg.org/spec/ServD/1.0/",
    "name" : "ServD"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Organization",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Organization",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Organization",
      "path" : "Organization"
    },
    {
      "id" : "Organization.identifier",
      "path" : "Organization.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de organización pagadora representada mediante Organization.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier.system",
      "path" : "Organization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización pagadora representada mediante Organization.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier.value",
      "path" : "Organization.identifier.value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de organización pagadora representada mediante Organization.identifier.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.active",
      "path" : "Organization.active",
      "short" : "Vigencia administrativa del registro",
      "definition" : "Vigencia administrativa del registro. Información de organización pagadora representada mediante Organization.active.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.type",
      "path" : "Organization.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de organización pagadora representada mediante Organization.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.name",
      "path" : "Organization.name",
      "short" : "Razon social del maestro",
      "definition" : "Razon social del maestro.",
      "comment" : "Organización:1: Fuente: Obligatorio; tipo: Texto. Razón social oficial; confirmar obligatoriedad RDA.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.alias",
      "path" : "Organization.alias",
      "short" : "Nombre comercial del maestro",
      "definition" : "Nombre comercial del maestro.",
      "comment" : "Organización:2: Fuente: Condicional; tipo: Texto. Nombre comercial alternativo; no crear otra Organization sólo por alias.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.telecom",
      "path" : "Organization.telecom",
      "short" : "Organización pagadora · telecom",
      "definition" : "Organización pagadora · telecom. Información de organización pagadora representada mediante Organization.telecom.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.telecom.value",
      "path" : "Organization.telecom.value",
      "short" : "Número de contacto. Debe manejarse como texto / Correo electronico del maestro / Sitio web del maestro",
      "definition" : "Número de contacto. Debe manejarse como texto. Correo electronico del maestro. Sitio web del maestro.",
      "comment" : "Organización:12: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. String; use=work si corresponde. Organización:13: Fuente: Condicional; tipo: Texto. Contacto institucional. Organización:14: Fuente: Condicional; tipo: Texto. URL institucional; usar ContactPoint.system=url."
    },
    {
      "id" : "Organization.address",
      "path" : "Organization.address",
      "short" : "Organización pagadora · address",
      "definition" : "Organización pagadora · address. Información de organización pagadora representada mediante Organization.address.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.address.city.extension",
      "path" : "Organization.address.city.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de organización pagadora representada mediante Organization.address.city.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Organization.address.city.extension:municipality",
      "path" : "Organization.address.city.extension",
      "sliceName" : "municipality",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Organization.address.state.extension",
      "path" : "Organization.address.state.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de organización pagadora representada mediante Organization.address.state.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Organization.address.state.extension:department",
      "path" : "Organization.address.state.extension",
      "sliceName" : "department",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Organization.address.country.extension",
      "path" : "Organization.address.country.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de organización pagadora representada mediante Organization.address.country.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Organization.address.country.extension:countryCode",
      "path" : "Organization.address.country.extension",
      "sliceName" : "countryCode",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Organization.contact",
      "path" : "Organization.contact",
      "short" : "Organización pagadora · contact",
      "definition" : "Organización pagadora · contact. Información de organización pagadora representada mediante Organization.contact.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
