# Organización prestadora - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Organización prestadora - Coomeva 

**Usages:**

* Refer to this Profile: [Solicitud de autorización financiera - Coomeva](StructureDefinition-claim-coomeva.md), [Informe diagnóstico - Coomeva](StructureDefinition-diagnostic-report-coomeva.md), [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md), [Episodio de seguimiento - Coomeva](StructureDefinition-episode-of-care-coomeva.md)... Show 5 more, [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md), [Sede - Coomeva](StructureDefinition-location-coomeva.md), [Resultado de laboratorio - Coomeva](StructureDefinition-observation-laboratory-coomeva.md), [Afiliación de red - Coomeva](StructureDefinition-organization-affiliation-coomeva.md) and [Rol del profesional - Coomeva](StructureDefinition-practitioner-role-coomeva.md)
* Examples for this Profile: [IPS Ejemplo 1](Organization-organization-provider-ejemplo-1.md) and [IPS Ejemplo 2](Organization-organization-provider-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-organization-provider-coomeva.json)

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

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 21 elements

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva](StructureDefinition-service-complexity-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Organization.identifier
* The element 1 is sliced based on the value of Organization.type

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Organization](http://hl7.org/fhir/R4/organization.html) .

** Summary **

Mandatory: 6 elements
 Must-Support: 21 elements

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva](StructureDefinition-service-complexity-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Organization.identifier
* The element 1 is sliced based on the value of Organization.type

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-organization-provider-coomeva.csv), [Excel](../StructureDefinition-organization-provider-coomeva.xlsx), [Schematron](../StructureDefinition-organization-provider-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "organization-provider-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva",
  "version" : "0.1.0",
  "name" : "OrganizationProviderCoomeva",
  "title" : "Organización prestadora - Coomeva",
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
  "description" : "Prestador con identidad institucional, NIT y REPS separados. La complejidad operativa se conserva sin convertirla automáticamente en nivel nacional.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nPrestador con identidad institucional, NIT y REPS separados. La complejidad operativa se conserva sin convertirla automáticamente en nivel nacional.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
      "id" : "Organization.extension",
      "path" : "Organization.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de organización prestadora representada mediante Organization.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Organization.extension:operationalComplexity",
      "path" : "Organization.extension",
      "sliceName" : "operationalComplexity",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier",
      "path" : "Organization.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "rules" : "open"
      },
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de organización prestadora representada mediante Organization.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 3,
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier.system",
      "path" : "Organization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier.value",
      "path" : "Organization.identifier.value",
      "short" : "Identificador tributario; manejar como texto / Codigo de verificación del maestro / Codigo interno del maestro / Código REPS/habilitación aplicable / Identificador persistente del prestador / Código oficial del prestador en REPS",
      "definition" : "Identificador tributario; manejar como texto. Codigo de verificación del maestro. Codigo interno del maestro. Código REPS/habilitación aplicable. Identificador persistente del prestador. Código oficial del prestador en REPS.",
      "comment" : "Organización:3: Fuente: Obligatorio; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. Slice TaxIdentifier RDA; string; system de NIT según RDA; separar del identificador REPS. Verificar el patrón de id y la normalización del DV en la versión fijada. Organización:4: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. Dígito de verificación del NIT: componer representación exigida por RDA si corresponde, conservar DV como parte/extension sólo si necesidad; no identificador independiente. Dato componente: no se asigna a un segundo Identifier.value salvo sistema identificador independiente real. Organización:5: Fuente: Obligatorio; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. Namespace código interno; evaluar si coincide con ID único (23); slicing RDA debe permitirlo. Organización:6: Fuente: Obligatorio; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. REPS/habilitación prestador; RDA 1..1 dentro de slice obligatorio; contrastar con ítem 24. Organización:23: Fuente: Obligatorio; tipo: Texto. Identificador persistente con system propio; resolver duplicidad con código interno. Organización:24: Fuente: Obligatorio; tipo: Número. Mismo identificador que ítem 6 si catálogo lo confirma; si no, separar sistemas; conservar ceros.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier.period",
      "path" : "Organization.identifier.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de organización prestadora representada mediante Organization.identifier.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"
      }]
    },
    {
      "id" : "Organization.identifier.period.start",
      "path" : "Organization.identifier.period.start",
      "short" : "Fecha de expedición/habilitación del maestro",
      "definition" : "Fecha de expedición/habilitación del maestro.",
      "comment" : "Organización:7: Fuente: Condicional; tipo: Fecha. Vigencia de habilitación, no vigencia contractual; confirmar si fecha corresponde realmente al identificador."
    },
    {
      "id" : "Organization.identifier.period.end",
      "path" : "Organization.identifier.period.end",
      "short" : "Fecha de vencimiento del maestro",
      "definition" : "Fecha de vencimiento del maestro.",
      "comment" : "Organización:8: Fuente: Condicional; tipo: Fecha. Vencimiento del identificador si existe; no inventar caducidad."
    },
    {
      "id" : "Organization.identifier:institutional",
      "path" : "Organization.identifier",
      "sliceName" : "institutional",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier:institutional.system",
      "path" : "Organization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.identifier[institutional].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization"
    },
    {
      "id" : "Organization.identifier:nit",
      "path" : "Organization.identifier",
      "sliceName" : "nit",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier:nit.system",
      "path" : "Organization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.identifier[nit].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/NamingSystem/DIAN"
    },
    {
      "id" : "Organization.identifier:reps",
      "path" : "Organization.identifier",
      "sliceName" : "reps",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Organization.identifier:reps.system",
      "path" : "Organization.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.identifier[reps].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/NamingSystem/REPS"
    },
    {
      "id" : "Organization.active",
      "path" : "Organization.active",
      "short" : "Estado del maestro",
      "definition" : "Estado del maestro.",
      "comment" : "Organización:9: Fuente: Condicional; tipo: Texto. Estado administrativo booleano; si estado de habilitación no es binario usar evidencia/registro separado; no perder significado.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.type",
      "path" : "Organization.type",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "$this"
        }],
        "rules" : "open"
      },
      "short" : "Clase de prestador del maestro / Naturaleza juridica del maestro / Nivel o capacidad resolutiva cuando aplique",
      "definition" : "Clase de prestador del maestro. Naturaleza juridica del maestro. Nivel o capacidad resolutiva cuando aplique.",
      "comment" : "Organización:10: Fuente: Condicional; tipo: Lista desplegable. Clase de prestador; distinguir tipo institucional y naturaleza; revisar slice RDA. Terminología: PROVIDERTYPE. Organización:11: Fuente: Condicional; tipo: Texto. Slice LegalNatureType RDA 0..1, binding required; no duplicar clase de prestador. Terminología: LEGALNATURE. Organización:26: Fuente: Condicional; tipo: Lista. Nota matriz: Definir Alma , Mediana o Baja. Slice HealthcareLevel RDA 0..1, niveles I-IV. Matriz solicita alta/media/baja (texto contiene Alma); no equivalencia automática; homologación aprobada o catálogo separado. Terminología: LEVEL.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.type:providerClass",
      "path" : "Organization.type",
      "sliceName" : "providerClass",
      "short" : "Organización prestadora · type[providerClass]",
      "definition" : "Organización prestadora · type[providerClass]. Información de organización prestadora representada mediante Organization.type[providerClass].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianProviderClassCodes"
      }
    },
    {
      "id" : "Organization.type:providerClass.coding.system",
      "path" : "Organization.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.type[providerClass].coding.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianProviderClass"
    },
    {
      "id" : "Organization.type:legalNature",
      "path" : "Organization.type",
      "sliceName" : "legalNature",
      "short" : "Organización prestadora · type[legalNature]",
      "definition" : "Organización prestadora · type[legalNature]. Información de organización prestadora representada mediante Organization.type[legalNature].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianLegalNatureTypeCodes"
      }
    },
    {
      "id" : "Organization.type:legalNature.coding.system",
      "path" : "Organization.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.type[legalNature].coding.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianLegalNatureType"
    },
    {
      "id" : "Organization.type:healthcareLevel",
      "path" : "Organization.type",
      "sliceName" : "healthcareLevel",
      "short" : "Organización prestadora · type[healthcareLevel]",
      "definition" : "Organización prestadora · type[healthcareLevel]. Información de organización prestadora representada mediante Organization.type[healthcareLevel].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianHealthcareLevelCodes"
      }
    },
    {
      "id" : "Organization.type:healthcareLevel.coding.system",
      "path" : "Organization.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de organización prestadora representada mediante Organization.type[healthcareLevel].coding.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianHealthcareLevel"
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
      "short" : "Organización prestadora · telecom",
      "definition" : "Organización prestadora · telecom. Información de organización prestadora representada mediante Organization.telecom.",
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
      "short" : "Organización prestadora · address",
      "definition" : "Organización prestadora · address. Información de organización prestadora representada mediante Organization.address.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.address.line",
      "path" : "Organization.address.line",
      "short" : "Dirección del maestro",
      "definition" : "Dirección del maestro.",
      "comment" : "Organización:15: Fuente: Condicional; tipo: Texto. Dirección administrativa; no confundir con sede asistencial."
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
      "definition" : "Información complementaria definida por extensión. Información de organización prestadora representada mediante Organization.address.city.extension.",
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
      "id" : "Organization.address.city.extension:municipality.value[x]",
      "path" : "Organization.address.city.extension.value[x]",
      "short" : "Municipio del maestro",
      "definition" : "Municipio del maestro.",
      "comment" : "Organización:16: Fuente: Condicional; tipo: Lista desplegable. city textual y código DIVIPOLA según RDA; verificar slice. Terminología: MUNI."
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
      "definition" : "Información complementaria definida por extensión. Información de organización prestadora representada mediante Organization.address.state.extension.",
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
      "id" : "Organization.address.state.extension:department.value[x]",
      "path" : "Organization.address.state.extension.value[x]",
      "short" : "Departamento del maestro",
      "definition" : "Departamento del maestro.",
      "comment" : "Organización:17: Fuente: Condicional; tipo: Lista desplegable. state textual y código DIVIPOLA según RDA. Terminología: DEPT."
    },
    {
      "id" : "Organization.address.country",
      "path" : "Organization.address.country",
      "short" : "Pais del maestro",
      "definition" : "Pais del maestro.",
      "comment" : "Organización:18: Fuente: Condicional; tipo: Lista desplegable. País; country string, si requiere código usar extensión de país compatible con RDA; respetar fixed CO si padre lo fija. Terminología: COUNTRY."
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
      "definition" : "Información complementaria definida por extensión. Información de organización prestadora representada mediante Organization.address.country.extension.",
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
      "id" : "Organization.partOf",
      "path" : "Organization.partOf",
      "short" : "Organización prestadora · partOf",
      "definition" : "Organización prestadora · partOf. Información de organización prestadora representada mediante Organization.partOf.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.contact",
      "path" : "Organization.contact",
      "short" : "Organización prestadora · contact",
      "definition" : "Organización prestadora · contact. Información de organización prestadora representada mediante Organization.contact.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Organization.contact.purpose",
      "path" : "Organization.contact.purpose",
      "short" : "Tipo de contacto del maestro",
      "definition" : "Tipo de contacto del maestro.",
      "comment" : "Organización:19: Fuente: Condicional; tipo: Texto. Tipo de contacto: propósito funcional; distinguir representante legal y otros. Terminología: CONTACTPURPOSE."
    },
    {
      "id" : "Organization.contact.name.text",
      "path" : "Organization.contact.name.text",
      "short" : "Nombre de contacto de representante legal del maestro",
      "definition" : "Nombre de contacto de representante legal del maestro.",
      "comment" : "Organización:20: Fuente: Condicional; tipo: Texto. Contacto del representante legal; si nombre estructurado usar given/family; registrar purpose correspondiente."
    },
    {
      "id" : "Organization.contact.telecom.value",
      "path" : "Organization.contact.telecom.value",
      "short" : "Telefono de contacto del maestro / Correo de contacto del maestro",
      "definition" : "Telefono de contacto del maestro. Correo de contacto del maestro.",
      "comment" : "Organización:21: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. String; asociar al mismo contacto, no Organization.telecom global. Organización:22: Fuente: Condicional; tipo: Texto. Correo del contacto específico."
    }]
  }
}

```
