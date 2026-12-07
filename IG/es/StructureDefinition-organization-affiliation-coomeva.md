# Afiliación de red - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Afiliación de red - Coomeva 

**Usages:**

* Examples for this Profile: [OrganizationAffiliation/organization-affiliation-ejemplo-1](OrganizationAffiliation-organization-affiliation-ejemplo-1.md) and [OrganizationAffiliation/organization-affiliation-ejemplo-2](OrganizationAffiliation-organization-affiliation-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-organization-affiliation-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [OrganizationAffiliation](http://hl7.org/fhir/R4/organizationaffiliation.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [OrganizationAffiliation](http://hl7.org/fhir/R4/organizationaffiliation.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 8 elements

**Structures**

This structure refers to these other structures:

* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [OrganizationAffiliation](http://hl7.org/fhir/R4/organizationaffiliation.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [OrganizationAffiliation](http://hl7.org/fhir/R4/organizationaffiliation.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 8 elements

**Structures**

This structure refers to these other structures:

* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-organization-affiliation-coomeva.csv), [Excel](../StructureDefinition-organization-affiliation-coomeva.xlsx), [Schematron](../StructureDefinition-organization-affiliation-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "organization-affiliation-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-affiliation-coomeva",
  "version" : "0.1.0",
  "name" : "OrganizationAffiliationCoomeva",
  "title" : "Afiliación de red - Coomeva",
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
  "description" : "Relación administrativa entre organizaciones, red y vigencia contractual.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nRelación administrativa entre organizaciones, red y vigencia contractual.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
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
  "type" : "OrganizationAffiliation",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/OrganizationAffiliation",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "OrganizationAffiliation",
      "path" : "OrganizationAffiliation"
    },
    {
      "id" : "OrganizationAffiliation.active",
      "path" : "OrganizationAffiliation.active",
      "short" : "Vigencia administrativa del registro",
      "definition" : "Vigencia administrativa del registro. Información de afiliación de red representada mediante OrganizationAffiliation.active.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.period",
      "path" : "OrganizationAffiliation.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de afiliación de red representada mediante OrganizationAffiliation.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-affiliation-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.period.start",
      "path" : "OrganizationAffiliation.period.start",
      "short" : "Inicio de vigencia en la red contratada",
      "definition" : "Inicio de vigencia en la red contratada.",
      "comment" : "Organización:27: Fuente: Condicional; tipo: Fecha. Vigencia de vinculación con la red; si contrato jurídico usar Contract aparte si alcance lo exige."
    },
    {
      "id" : "OrganizationAffiliation.period.end",
      "path" : "OrganizationAffiliation.period.end",
      "short" : "Fin de vigencia contractual",
      "definition" : "Fin de vigencia contractual.",
      "comment" : "Organización:28: Fuente: Condicional; tipo: Fecha. Fin contractual; no fecha de vencimiento de REPS."
    },
    {
      "id" : "OrganizationAffiliation.organization",
      "path" : "OrganizationAffiliation.organization",
      "short" : "Organización del vínculo",
      "definition" : "Organización del vínculo. Información de afiliación de red representada mediante OrganizationAffiliation.organization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.participatingOrganization",
      "path" : "OrganizationAffiliation.participatingOrganization",
      "short" : "Afiliación de red · participatingOrganization",
      "definition" : "Afiliación de red · participatingOrganization. Información de afiliación de red representada mediante OrganizationAffiliation.participatingOrganization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.network",
      "path" : "OrganizationAffiliation.network",
      "short" : "Afiliación de red · network",
      "definition" : "Afiliación de red · network. Información de afiliación de red representada mediante OrganizationAffiliation.network.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.code",
      "path" : "OrganizationAffiliation.code",
      "short" : "Clasifica el prestador como red propia, externa o aliada",
      "definition" : "Clasifica el prestador como red propia, externa o aliada.",
      "comment" : "Organización:25: Fuente: Obligatorio; tipo: Lista. Red propia/externa/aliada es relación con Coomeva; no naturaleza inherente del prestador; OrganizationAffiliation.network/organization/participatingOrganization. Terminología: NETWORK.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/network-type-coomeva"
      }
    },
    {
      "id" : "OrganizationAffiliation.location",
      "path" : "OrganizationAffiliation.location",
      "short" : "Sede o ubicación",
      "definition" : "Sede o ubicación. Información de afiliación de red representada mediante OrganizationAffiliation.location.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "OrganizationAffiliation.healthcareService",
      "path" : "OrganizationAffiliation.healthcareService",
      "short" : "Afiliación de red · healthcareService",
      "definition" : "Afiliación de red · healthcareService. Información de afiliación de red representada mediante OrganizationAffiliation.healthcareService.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
