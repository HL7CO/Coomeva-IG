# Profesional - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Profesional - Coomeva 

**Usages:**

* Refer to this Profile: [Informe diagnóstico - Coomeva](StructureDefinition-diagnostic-report-coomeva.md), [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md), [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md), [Rol del profesional - Coomeva](StructureDefinition-practitioner-role-coomeva.md) and [Orden de servicio - Coomeva](StructureDefinition-service-request-coomeva.md)
* Examples for this Profile: [Practitioner/practitioner-ejemplo-1](Practitioner-practitioner-ejemplo-1.md) and [Practitioner/practitioner-ejemplo-2](Practitioner-practitioner-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-practitioner-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Practitioner](http://hl7.org/fhir/R4/practitioner.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Practitioner](http://hl7.org/fhir/R4/practitioner.html) .

** Summary **

Mandatory: 16 elements(2 nested mandatory elements)
 Must-Support: 23 elements

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva](StructureDefinition-practitioner-nationality-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName](StructureDefinition-ExtensionFathersFamilyName.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName](StructureDefinition-ExtensionMothersFamilyName.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva](StructureDefinition-address-zone-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Practitioner.identifier
* The element 1 is sliced based on the value of Practitioner.identifier.type.coding
* The element 1 is sliced based on the value of Practitioner.name

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Practitioner](http://hl7.org/fhir/R4/practitioner.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Practitioner](http://hl7.org/fhir/R4/practitioner.html) .

** Summary **

Mandatory: 16 elements(2 nested mandatory elements)
 Must-Support: 23 elements

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva](StructureDefinition-practitioner-nationality-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName](StructureDefinition-ExtensionFathersFamilyName.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName](StructureDefinition-ExtensionMothersFamilyName.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva](StructureDefinition-address-zone-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Practitioner.identifier
* The element 1 is sliced based on the value of Practitioner.identifier.type.coding
* The element 1 is sliced based on the value of Practitioner.name

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-practitioner-coomeva.csv), [Excel](../StructureDefinition-practitioner-coomeva.xlsx), [Schematron](../StructureDefinition-practitioner-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "practitioner-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva",
  "version" : "0.1.0",
  "name" : "PractitionerCoomeva",
  "title" : "Profesional - Coomeva",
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
  "description" : "Identidad y credenciales del profesional; los vínculos de red y especialidades ejercidas pertenecen al rol.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nIdentidad y credenciales del profesional; los vínculos de red y especialidades ejercidas pertenecen al rol.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "Practitioner",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Practitioner",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Practitioner",
      "path" : "Practitioner"
    },
    {
      "id" : "Practitioner.extension",
      "path" : "Practitioner.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Practitioner.extension:nationality",
      "path" : "Practitioner.extension",
      "sliceName" : "nationality",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-nationality-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.extension:nationality.value[x]",
      "path" : "Practitioner.extension.value[x]",
      "short" : "Nacionalidad del maestro",
      "definition" : "Nacionalidad del maestro.",
      "comment" : "Profesionales:10: Fuente: Condicional; tipo: Lista desplegable. Extensión candidata de nacionalidad (no asumir que extensión PatientRDA admite Practitioner); verificar contexto o reutilizar extensión general. Terminología: COUNTRY."
    },
    {
      "id" : "Practitioner.identifier",
      "path" : "Practitioner.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "$this"
        }],
        "rules" : "open"
      },
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de profesional representada mediante Practitioner.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 2,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier.type.coding",
      "path" : "Practitioner.identifier.type.coding",
      "short" : "Tipo de identificación conforme al catálogo institucional/nacional",
      "definition" : "Tipo de identificación conforme al catálogo institucional/nacional.",
      "comment" : "Profesionales:5: Fuente: Obligatorio; tipo: Lista desplegable. Identificación nacional; coding internacional y colombiano según perfil RDA. Terminología: DOC."
    },
    {
      "id" : "Practitioner.identifier.system",
      "path" : "Practitioner.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de profesional representada mediante Practitioner.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier.value",
      "path" : "Practitioner.identifier.value",
      "short" : "Identificador documental. Debe manejarse como texto / Identificador persistente del profesional de acuerdo a parametrizacción de Coomeva",
      "definition" : "Identificador documental. Debe manejarse como texto. Identificador persistente del profesional de acuerdo a parametrizacción de Coomeva",
      "comment" : "Profesionales:6: Fuente: Obligatorio; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. String, identificar slice nacional; no usar id REST. Profesionales:19: Fuente: Obligatorio; tipo: Texto. Namespace Coomeva; comprobar slicing de identifier RDA antes de derivar.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier:national",
      "path" : "Practitioner.identifier",
      "sliceName" : "national",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier:national.type",
      "path" : "Practitioner.identifier.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de profesional representada mediante Practitioner.identifier[national].type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier:national.type.coding",
      "path" : "Practitioner.identifier.type.coding",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "rules" : "open"
      },
      "short" : "Codificaciones equivalentes del concepto",
      "definition" : "Codificaciones equivalentes del concepto. Información de profesional representada mediante Practitioner.identifier[national].type.coding.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Practitioner.identifier:national.type.coding:colombian",
      "path" : "Practitioner.identifier.type.coding",
      "sliceName" : "colombian",
      "short" : "Profesional · identifier[national].type.coding[colombian]",
      "definition" : "Profesional · identifier[national].type.coding[colombian]. Información de profesional representada mediante Practitioner.identifier[national].type.coding[colombian].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianPersonIdentifierCodes"
      }
    },
    {
      "id" : "Practitioner.identifier:national.type.coding:colombian.system",
      "path" : "Practitioner.identifier.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de profesional representada mediante Practitioner.identifier[national].type.coding[colombian].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianPersonIdentifier"
    },
    {
      "id" : "Practitioner.identifier:national.type.coding:colombian.code",
      "path" : "Practitioner.identifier.type.coding.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de profesional representada mediante Practitioner.identifier[national].type.coding[colombian].code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier:institutional",
      "path" : "Practitioner.identifier",
      "sliceName" : "institutional",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.identifier:institutional.system",
      "path" : "Practitioner.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de profesional representada mediante Practitioner.identifier[institutional].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/practitioner"
    },
    {
      "id" : "Practitioner.active",
      "path" : "Practitioner.active",
      "short" : "Vigencia administrativa del registro",
      "definition" : "Vigencia administrativa del registro. Información de profesional representada mediante Practitioner.active.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name",
      "path" : "Practitioner.name",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "use"
        }],
        "rules" : "open"
      },
      "short" : "Nombre registrado",
      "definition" : "Nombre registrado. Información de profesional representada mediante Practitioner.name.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name:official",
      "path" : "Practitioner.name",
      "sliceName" : "official",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name:official.use",
      "path" : "Practitioner.name.use",
      "short" : "Uso del dato en su contexto",
      "definition" : "Uso del dato en su contexto. Información de profesional representada mediante Practitioner.name[official].use.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "patternCode" : "official"
    },
    {
      "id" : "Practitioner.name:official.family",
      "path" : "Practitioner.name.family",
      "short" : "Apellidos completos",
      "definition" : "Apellidos completos. Información de profesional representada mediante Practitioner.name[official].family.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name:official.family.extension",
      "path" : "Practitioner.name.family.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.name[official].family.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Practitioner.name:official.family.extension:firstFamily",
      "path" : "Practitioner.name.family.extension",
      "sliceName" : "firstFamily",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name:official.family.extension:firstFamily.value[x]",
      "path" : "Practitioner.name.family.extension.value[x]",
      "short" : "Primer apellido registrado",
      "definition" : "Primer apellido registrado.",
      "comment" : "Profesionales:3: Fuente: Obligatorio; tipo: Texto. RDA extensión de apellido; family contiene apellido completo."
    },
    {
      "id" : "Practitioner.name:official.family.extension:secondFamily",
      "path" : "Practitioner.name.family.extension",
      "sliceName" : "secondFamily",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.name:official.family.extension:secondFamily.value[x]",
      "path" : "Practitioner.name.family.extension.value[x]",
      "short" : "Segundo apellido, cuando aplique",
      "definition" : "Segundo apellido, cuando aplique.",
      "comment" : "Profesionales:4: Fuente: Condicional; tipo: Texto. RDA extensión; omitir si no existe."
    },
    {
      "id" : "Practitioner.name:official.given",
      "path" : "Practitioner.name.given",
      "short" : "Primer nombre registrado del individuo / Segundo nombre, cuando aplique",
      "definition" : "Primer nombre registrado del individuo. Segundo nombre, cuando aplique.",
      "comment" : "Profesionales:1: Fuente: Obligatorio; tipo: Texto. Primer nombre; verificar slice oficial RDA. Profesionales:2: Fuente: Condicional; tipo: Texto. Segundo nombre opcional; respetar orden.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.telecom",
      "path" : "Practitioner.telecom",
      "short" : "Profesional · telecom",
      "definition" : "Profesional · telecom. Información de profesional representada mediante Practitioner.telecom.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.telecom.value",
      "path" : "Practitioner.telecom.value",
      "short" : "Correo electronico del maestro / Número de contacto. Debe manejarse como texto",
      "definition" : "Correo electronico del maestro. Número de contacto. Debe manejarse como texto.",
      "comment" : "Profesionales:16: Fuente: Condicional; tipo: Texto. Identificar uso home/work; teléfono y correo de rol pueden estar en PractitionerRole. Profesionales:18: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. String; validar país/indicativo; preservar información de contacto."
    },
    {
      "id" : "Practitioner.address",
      "path" : "Practitioner.address",
      "short" : "Profesional · address",
      "definition" : "Profesional · address. Información de profesional representada mediante Practitioner.address.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.address.extension",
      "path" : "Practitioner.address.extension",
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.address.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Practitioner.address.extension:zone",
      "path" : "Practitioner.address.extension",
      "sliceName" : "zone",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.address.extension:zone.value[x]",
      "path" : "Practitioner.address.extension.value[x]",
      "short" : "Zona del maestro",
      "definition" : "Zona del maestro.",
      "comment" : "Profesionales:14: Fuente: Condicional; tipo: Lista desplegable. Verificar contexto de extensión RDA; si no admite Practitioner.address, extensión compatible candidata; no reutilizar inválidamente. Terminología: ZONE."
    },
    {
      "id" : "Practitioner.address.line",
      "path" : "Practitioner.address.line",
      "short" : "Dirección del maestro",
      "definition" : "Dirección del maestro.",
      "comment" : "Profesionales:15: Fuente: Condicional; tipo: Texto. Domicilio personal; no equivale a dirección laboral exigida por RDA si se incluye address."
    },
    {
      "id" : "Practitioner.address.city",
      "path" : "Practitioner.address.city",
      "short" : "Ciudad de residencia del maestro",
      "definition" : "Ciudad de residencia del maestro.",
      "comment" : "Profesionales:13: Fuente: Condicional; tipo: Lista desplegable. DIVIPOLA mediante extensión de city si contexto permitido. Terminología: MUNI."
    },
    {
      "id" : "Practitioner.address.city.extension",
      "path" : "Practitioner.address.city.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.address.city.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Practitioner.address.city.extension:municipality",
      "path" : "Practitioner.address.city.extension",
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
      "id" : "Practitioner.address.state",
      "path" : "Practitioner.address.state",
      "short" : "Departamento de residencia del maestro",
      "definition" : "Departamento de residencia del maestro.",
      "comment" : "Profesionales:12: Fuente: Condicional; tipo: Lista desplegable. DIVIPOLA mediante extensión de state si contexto permitido; distinguir domicilio laboral. Terminología: DEPT."
    },
    {
      "id" : "Practitioner.address.state.extension",
      "path" : "Practitioner.address.state.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.address.state.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Practitioner.address.state.extension:department",
      "path" : "Practitioner.address.state.extension",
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
      "id" : "Practitioner.address.country",
      "path" : "Practitioner.address.country",
      "short" : "Pais de residencia del maestro",
      "definition" : "Pais de residencia del maestro.",
      "comment" : "Profesionales:11: Fuente: Condicional; tipo: Lista desplegable. Domicilio personal, RDA address work/physical y CO; no proyectar como dirección laboral. Si se requieren códigos, extensión de country compatible. Terminología: COUNTRY."
    },
    {
      "id" : "Practitioner.address.country.extension",
      "path" : "Practitioner.address.country.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de profesional representada mediante Practitioner.address.country.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Practitioner.address.country.extension:countryCode",
      "path" : "Practitioner.address.country.extension",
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
      "id" : "Practitioner.qualification",
      "path" : "Practitioner.qualification",
      "short" : "Profesional · qualification",
      "definition" : "Profesional · qualification. Información de profesional representada mediante Practitioner.qualification.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Practitioner.qualification.identifier.system",
      "path" : "Practitioner.qualification.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de profesional representada mediante Practitioner.qualification.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Practitioner.qualification.identifier.value",
      "path" : "Practitioner.qualification.identifier.value",
      "short" : "Número de registro o tarjeta profesional; manejar como texto / Identificador de registro profesional verificable",
      "definition" : "Número de registro o tarjeta profesional; manejar como texto. Identificador de registro profesional verificable.",
      "comment" : "Profesionales:9: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. Número como string; identificar entidad emisora y tipo; confirmar equivalencia o diferencia con registro RETHUS. Profesionales:20: Fuente: Condicional; tipo: Texto. RDA qualification:Rethus; identificar por sistema y emisor; verificar si registro es número o evidencia de inscripción.",
      "min" : 1
    },
    {
      "id" : "Practitioner.qualification.code",
      "path" : "Practitioner.qualification.code",
      "short" : "Profesion del maestro",
      "definition" : "Profesion del maestro.",
      "comment" : "Profesionales:7: Fuente: Condicional; tipo: Lista desplegable. Profesión acreditada, no rol de un encuentro; homologar a RETHUS cuando corresponda; verificar slices cerrados. Terminología: RETHUS.",
      "binding" : {
        "strength" : "preferred",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/RETHUSqualificationCodes"
      }
    },
    {
      "id" : "Practitioner.qualification.issuer",
      "path" : "Practitioner.qualification.issuer",
      "short" : "Universidad del maestro",
      "definition" : "Universidad del maestro.",
      "comment" : "Profesionales:17: Fuente: Condicional; tipo: Texto. Reference(Organization); universidad emisora del título, no entidad de registro RETHUS; crear qualification del título si necesario."
    }]
  }
}

```
