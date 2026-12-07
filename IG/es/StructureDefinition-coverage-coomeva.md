# Cobertura - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Cobertura - Coomeva 

**Usages:**

* Refer to this Profile: [Solicitud de autorización financiera - Coomeva](StructureDefinition-claim-coomeva.md)
* Examples for this Profile: [Coverage/coverage-ejemplo-1](Coverage-coverage-ejemplo-1.md) and [Coverage/coverage-ejemplo-2](Coverage-coverage-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-coverage-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Coverage](http://hl7.org/fhir/R4/coverage.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Coverage](http://hl7.org/fhir/R4/coverage.html) .

** Summary **

Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Coverage](http://hl7.org/fhir/R4/coverage.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Coverage](http://hl7.org/fhir/R4/coverage.html) .

** Summary **

Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-coverage-coomeva.csv), [Excel](../StructureDefinition-coverage-coomeva.xlsx), [Schematron](../StructureDefinition-coverage-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "coverage-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva",
  "version" : "0.1.0",
  "name" : "CoverageCoomeva",
  "title" : "Cobertura - Coomeva",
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
  "description" : "Relación de aseguramiento voluntario, beneficiario y pagador; distingue producto de relación con el suscriptor.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nRelación de aseguramiento voluntario, beneficiario y pagador; distingue producto de relación con el suscriptor.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  },
  {
    "identity" : "cdanetv4",
    "uri" : "http://www.cda-adc.ca/en/services/cdanet/",
    "name" : "Canadian Dental Association eclaims standard"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "cpha3pharm",
    "uri" : "http://www.pharmacists.ca/",
    "name" : "Canadian Pharmacy Associaiton eclaims standard"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Coverage",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Coverage",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Coverage",
      "path" : "Coverage"
    },
    {
      "id" : "Coverage.identifier",
      "path" : "Coverage.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de cobertura representada mediante Coverage.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Coverage.status",
      "path" : "Coverage.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de cobertura representada mediante Coverage.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Coverage.type",
      "path" : "Coverage.type",
      "short" : "Tipo de vinculación del maestro",
      "definition" : "Tipo de vinculación del maestro.",
      "comment" : "Pacientes:14: Fuente: Condicional; tipo: Lista desplegable. Si tipo de vinculación significa régimen usar type; si afiliación respecto al titular usar Coverage.relationship; si vínculo contractual Coomeva aclarar catálogo. Terminología: COVERAGE.",
      "mustSupport" : true
    },
    {
      "id" : "Coverage.subscriberId",
      "path" : "Coverage.subscriberId",
      "short" : "Cobertura · subscriberId",
      "definition" : "Cobertura · subscriberId. Información de cobertura representada mediante Coverage.subscriberId.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Coverage.beneficiary",
      "path" : "Coverage.beneficiary",
      "short" : "Beneficiario de la cobertura",
      "definition" : "Beneficiario de la cobertura. Información de cobertura representada mediante Coverage.beneficiary.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Coverage.relationship",
      "path" : "Coverage.relationship",
      "short" : "Cobertura · relationship",
      "definition" : "Cobertura · relationship. Información de cobertura representada mediante Coverage.relationship.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Coverage.period",
      "path" : "Coverage.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de cobertura representada mediante Coverage.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Coverage.payor",
      "path" : "Coverage.payor",
      "short" : "Asegurador/eps del maestro",
      "definition" : "Asegurador/eps del maestro.",
      "comment" : "Pacientes:15: Fuente: Condicional; tipo: Lista desplegable. Referencia a Organization aseguradora; RDA Patient.managingOrganization 0..1 para EAPB; proyectar sólo cuando aplique, no confundir aseguramiento con administración del registro.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Coverage.class",
      "path" : "Coverage.class",
      "short" : "Ámbito asistencial",
      "definition" : "Ámbito asistencial. Información de cobertura representada mediante Coverage.class.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
