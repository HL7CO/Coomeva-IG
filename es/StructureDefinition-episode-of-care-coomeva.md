# Episodio de seguimiento - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Episodio de seguimiento - Coomeva 

**Usages:**

* Examples for this Profile: [EpisodeOfCare/episode-of-care-ejemplo-1](EpisodeOfCare-episode-of-care-ejemplo-1.md) and [EpisodeOfCare/episode-of-care-ejemplo-2](EpisodeOfCare-episode-of-care-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-episode-of-care-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [EpisodeOfCare](http://hl7.org/fhir/R4/episodeofcare.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [EpisodeOfCare](http://hl7.org/fhir/R4/episodeofcare.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [EpisodeOfCare](http://hl7.org/fhir/R4/episodeofcare.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [EpisodeOfCare](http://hl7.org/fhir/R4/episodeofcare.html) .

** Summary **

Mandatory: 1 element
 Must-Support: 9 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Organización pagadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva)](StructureDefinition-organization-payer-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-episode-of-care-coomeva.csv), [Excel](../StructureDefinition-episode-of-care-coomeva.xlsx), [Schematron](../StructureDefinition-episode-of-care-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "episode-of-care-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/episode-of-care-coomeva",
  "version" : "0.1.0",
  "name" : "EpisodeOfCareCoomeva",
  "title" : "Episodio de seguimiento - Coomeva",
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
  "description" : "Agrupación longitudinal de encuentros de un paciente en un programa; no crea un episodio por cada consulta.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nAgrupación longitudinal de encuentros de un paciente en un programa; no crea un episodio por cada consulta.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "EpisodeOfCare",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/EpisodeOfCare",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "EpisodeOfCare",
      "path" : "EpisodeOfCare"
    },
    {
      "id" : "EpisodeOfCare.identifier",
      "path" : "EpisodeOfCare.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de episodio de seguimiento representada mediante EpisodeOfCare.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.status",
      "path" : "EpisodeOfCare.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de episodio de seguimiento representada mediante EpisodeOfCare.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.type",
      "path" : "EpisodeOfCare.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de episodio de seguimiento representada mediante EpisodeOfCare.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.diagnosis",
      "path" : "EpisodeOfCare.diagnosis",
      "short" : "Episodio de seguimiento · diagnosis",
      "definition" : "Episodio de seguimiento · diagnosis. Información de episodio de seguimiento representada mediante EpisodeOfCare.diagnosis.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.patient",
      "path" : "EpisodeOfCare.patient",
      "short" : "Paciente relacionado",
      "definition" : "Paciente relacionado. Información de episodio de seguimiento representada mediante EpisodeOfCare.patient.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.managingOrganization",
      "path" : "EpisodeOfCare.managingOrganization",
      "short" : "Organización responsable",
      "definition" : "Organización responsable. Información de episodio de seguimiento representada mediante EpisodeOfCare.managingOrganization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.period",
      "path" : "EpisodeOfCare.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de episodio de seguimiento representada mediante EpisodeOfCare.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/episode-of-care-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.careManager",
      "path" : "EpisodeOfCare.careManager",
      "short" : "Episodio de seguimiento · careManager",
      "definition" : "Episodio de seguimiento · careManager. Información de episodio de seguimiento representada mediante EpisodeOfCare.careManager.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "EpisodeOfCare.team",
      "path" : "EpisodeOfCare.team",
      "short" : "Episodio de seguimiento · team",
      "definition" : "Episodio de seguimiento · team. Información de episodio de seguimiento representada mediante EpisodeOfCare.team.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
