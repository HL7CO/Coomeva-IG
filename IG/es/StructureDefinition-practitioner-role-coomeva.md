# Rol del profesional - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Rol del profesional - Coomeva 

**Usages:**

* Refer to this Profile: [Informe diagnóstico - Coomeva](StructureDefinition-diagnostic-report-coomeva.md), [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md), [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md) and [Orden de servicio - Coomeva](StructureDefinition-service-request-coomeva.md)
* Examples for this Profile: [PractitionerRole/practitioner-role-ejemplo-1](PractitionerRole-practitioner-role-ejemplo-1.md) and [PractitionerRole/practitioner-role-ejemplo-2](PractitionerRole-practitioner-role-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-practitioner-role-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [PractitionerRole](http://hl7.org/fhir/R4/practitionerrole.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [PractitionerRole](http://hl7.org/fhir/R4/practitionerrole.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 8 elements

**Structures**

This structure refers to these other structures:

* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)
* [Oferta de servicios - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva)](StructureDefinition-healthcare-service-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [PractitionerRole](http://hl7.org/fhir/R4/practitionerrole.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [PractitionerRole](http://hl7.org/fhir/R4/practitionerrole.html) .

** Summary **

Mandatory: 3 elements
 Must-Support: 8 elements

**Structures**

This structure refers to these other structures:

* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)
* [Oferta de servicios - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva)](StructureDefinition-healthcare-service-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-practitioner-role-coomeva.csv), [Excel](../StructureDefinition-practitioner-role-coomeva.xlsx), [Schematron](../StructureDefinition-practitioner-role-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "practitioner-role-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva",
  "version" : "0.1.0",
  "name" : "PractitionerRoleCoomeva",
  "title" : "Rol del profesional - Coomeva",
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
  "description" : "Vinculación del profesional con organización, sedes, especialidades y servicios durante un periodo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nVinculación del profesional con organización, sedes, especialidades y servicios durante un periodo.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "PractitionerRole",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/PractitionerRole",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "PractitionerRole",
      "path" : "PractitionerRole"
    },
    {
      "id" : "PractitionerRole.active",
      "path" : "PractitionerRole.active",
      "short" : "Estado vigente del profesional en la red",
      "definition" : "Estado vigente del profesional en la red.",
      "comment" : "Profesionales:21: Fuente: Obligatorio; tipo: Lista. Estado en red, no equivale a Practitioner.active global; booleano; si estado del registro usar Practitioner.active.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.period",
      "path" : "PractitionerRole.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de rol del profesional representada mediante PractitionerRole.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.period.start",
      "path" : "PractitionerRole.period.start",
      "short" : "Inicio de vigencia de la vinculación",
      "definition" : "Inicio de vigencia de la vinculación.",
      "comment" : "Profesionales:26: Fuente: Condicional; tipo: Fecha. Inicio del vínculo por organización/sede/rol, no fecha de titulación."
    },
    {
      "id" : "PractitionerRole.period.end",
      "path" : "PractitionerRole.period.end",
      "short" : "Fin de vigencia cuando aplique",
      "definition" : "Fin de vigencia cuando aplique.",
      "comment" : "Profesionales:27: Fuente: Condicional; tipo: Fecha. Fin de vínculo; validar end >= start; no equivale al estado."
    },
    {
      "id" : "PractitionerRole.practitioner",
      "path" : "PractitionerRole.practitioner",
      "short" : "Profesional vinculado",
      "definition" : "Profesional vinculado. Información de rol del profesional representada mediante PractitionerRole.practitioner.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.organization",
      "path" : "PractitionerRole.organization",
      "short" : "Organización del vínculo",
      "definition" : "Organización del vínculo. Información de rol del profesional representada mediante PractitionerRole.organization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.code",
      "path" : "PractitionerRole.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de rol del profesional representada mediante PractitionerRole.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.specialty",
      "path" : "PractitionerRole.specialty",
      "short" : "Especialidad del maestro / Especialidades adicionales del profesional / Especialidad del profesional/servicio",
      "definition" : "Especialidad del maestro. Especialidades adicionales del profesional. Especialidad del profesional/servicio.",
      "comment" : "Profesionales:8: Fuente: Condicional; tipo: Lista desplegable. Especialidad ejercida; si título formal Practitioner.qualification.code adicional; no confundir título y rol. Terminología: SPECIALTY. Profesionales:22: Fuente: Condicional; tipo: Lista múltiple. Repetir CodeableConcept por especialidad; no concatenar; diferenciar formación formal. Terminología: SPECIALTY. Consulta:10: Fuente: Obligatorio; tipo: Código. Especialidad del servicio en acto; si del profesional usar PractitionerRole.specialty del participante; revisar semántica de serviceType RDA. Encounter.serviceType queda como ruta complementaria para CUPS de consulta, RDA binding CUPSConsultationCodes required; no trasladar especialidad del profesional sin homologación. Terminología: SPECIALTY, CUPS.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/c80-practice-codes"
      }
    },
    {
      "id" : "PractitionerRole.location",
      "path" : "PractitionerRole.location",
      "short" : "Sede en la que presta servicios",
      "definition" : "Sede en la que presta servicios.",
      "comment" : "Profesionales:24: Fuente: Condicional; tipo: Referencia. Reference(Location); registrar el contexto de vinculación y organización.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"]
      }]
    },
    {
      "id" : "PractitionerRole.healthcareService",
      "path" : "PractitionerRole.healthcareService",
      "short" : "Rol del profesional · healthcareService",
      "definition" : "Rol del profesional · healthcareService. Información de rol del profesional representada mediante PractitionerRole.healthcareService.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva"]
      }]
    },
    {
      "id" : "PractitionerRole.telecom",
      "path" : "PractitionerRole.telecom",
      "short" : "Rol del profesional · telecom",
      "definition" : "Rol del profesional · telecom. Información de rol del profesional representada mediante PractitionerRole.telecom.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "PractitionerRole.availableTime",
      "path" : "PractitionerRole.availableTime",
      "short" : "Rol del profesional · availableTime",
      "definition" : "Rol del profesional · availableTime. Información de rol del profesional representada mediante PractitionerRole.availableTime.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
