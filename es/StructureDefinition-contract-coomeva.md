# Instrumento contractual - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Instrumento contractual - Coomeva 

**Usages:**

* Examples for this Profile: [Contract/contract-ejemplo-1](Contract-contract-ejemplo-1.md) and [Contract/contract-ejemplo-2](Contract-contract-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-contract-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Contract](http://hl7.org/fhir/R4/contract.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Contract](http://hl7.org/fhir/R4/contract.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 9 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Contract](http://hl7.org/fhir/R4/contract.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Contract](http://hl7.org/fhir/R4/contract.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 9 elements

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-contract-coomeva.csv), [Excel](../StructureDefinition-contract-coomeva.xlsx), [Schematron](../StructureDefinition-contract-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "contract-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva",
  "version" : "0.1.0",
  "name" : "ContractCoomeva",
  "title" : "Instrumento contractual - Coomeva",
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
  "description" : "Contrato formal cuando se intercambia el instrumento; la vigencia de red continúa en OrganizationAffiliation.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nContrato formal cuando se intercambia el instrumento; la vigencia de red continúa en OrganizationAffiliation.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Contract",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Contract",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Contract",
      "path" : "Contract"
    },
    {
      "id" : "Contract.identifier",
      "path" : "Contract.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de instrumento contractual representada mediante Contract.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Contract.identifier.system",
      "path" : "Contract.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de instrumento contractual representada mediante Contract.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Contract.identifier.value",
      "path" : "Contract.identifier.value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de instrumento contractual representada mediante Contract.identifier.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Contract.status",
      "path" : "Contract.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de instrumento contractual representada mediante Contract.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Contract.issued",
      "path" : "Contract.issued",
      "short" : "Instante de disponibilidad",
      "definition" : "Instante de disponibilidad. Información de instrumento contractual representada mediante Contract.issued.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Contract.applies",
      "path" : "Contract.applies",
      "short" : "Vigencia del contrato",
      "definition" : "Vigencia del contrato. Información de instrumento contractual representada mediante Contract.applies.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Contract.subject",
      "path" : "Contract.subject",
      "short" : "Paciente al que corresponde la información",
      "definition" : "Paciente al que corresponde la información. Información de instrumento contractual representada mediante Contract.subject.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Contract.authority",
      "path" : "Contract.authority",
      "short" : "Instrumento contractual · authority",
      "definition" : "Instrumento contractual · authority. Información de instrumento contractual representada mediante Contract.authority.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Contract.title",
      "path" : "Contract.title",
      "short" : "Instrumento contractual · title",
      "definition" : "Instrumento contractual · title. Información de instrumento contractual representada mediante Contract.title.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Contract.term",
      "path" : "Contract.term",
      "short" : "Instrumento contractual · term",
      "definition" : "Instrumento contractual · term. Información de instrumento contractual representada mediante Contract.term.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Contract.legallyBinding[x]",
      "path" : "Contract.legallyBinding[x]",
      "short" : "Instrumento contractual · legallyBinding[x]",
      "definition" : "Instrumento contractual · legallyBinding[x]. Información de instrumento contractual representada mediante Contract.legallyBinding[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
