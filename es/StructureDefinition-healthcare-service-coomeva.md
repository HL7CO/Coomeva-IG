# Oferta de servicios - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Oferta de servicios - Coomeva 

**Usages:**

* Refer to this Profile: [Rol del profesional - Coomeva](StructureDefinition-practitioner-role-coomeva.md)
* Examples for this Profile: [Consulta de ejemplo 1](HealthcareService-healthcare-service-ejemplo-1.md) and [Consulta de ejemplo 2](HealthcareService-healthcare-service-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-healthcare-service-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HealthcareService](http://hl7.org/fhir/R4/healthcareservice.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HealthcareService](http://hl7.org/fhir/R4/healthcareservice.html) .

** Summary **

Mandatory: 9 elements
 Must-Support: 19 elements

**Structures**

This structure refers to these other structures:

* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva](StructureDefinition-service-modality-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-setting-coomeva](StructureDefinition-service-setting-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva](StructureDefinition-service-complexity-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva](StructureDefinition-requires-order-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-authorization-coomeva](StructureDefinition-requires-authorization-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [HealthcareService](http://hl7.org/fhir/R4/healthcareservice.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HealthcareService](http://hl7.org/fhir/R4/healthcareservice.html) .

** Summary **

Mandatory: 9 elements
 Must-Support: 19 elements

**Structures**

This structure refers to these other structures:

* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva](StructureDefinition-service-modality-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-setting-coomeva](StructureDefinition-service-setting-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva](StructureDefinition-service-complexity-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva](StructureDefinition-requires-order-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-authorization-coomeva](StructureDefinition-requires-authorization-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-healthcare-service-coomeva.csv), [Excel](../StructureDefinition-healthcare-service-coomeva.xlsx), [Schematron](../StructureDefinition-healthcare-service-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "healthcare-service-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva",
  "version" : "0.1.0",
  "name" : "HealthcareServiceCoomeva",
  "title" : "Oferta de servicios - Coomeva",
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
  "description" : "Oferta institucional de servicios con sedes, modalidad tecnológica, entorno y reglas de acceso.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nOferta institucional de servicios con sedes, modalidad tecnológica, entorno y reglas de acceso.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "HealthcareService",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/HealthcareService",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "HealthcareService",
      "path" : "HealthcareService"
    },
    {
      "id" : "HealthcareService.extension",
      "path" : "HealthcareService.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de oferta de servicios representada mediante HealthcareService.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "HealthcareService.extension:modality",
      "path" : "HealthcareService.extension",
      "sliceName" : "modality",
      "min" : 1,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-modality-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extension:modality.value[x]",
      "path" : "HealthcareService.extension.value[x]",
      "short" : "Presencial, telemedicina, domiciliaria u otra / Presencial, telemedicina, domiciliaria, etc",
      "definition" : "Presencial, telemedicina, domiciliaria u otra. Presencial, telemedicina, domiciliaria, etc.",
      "comment" : "Profesionales:25: Fuente: Condicional; tipo: Lista. Modalidad del servicio; PractitionerRole.healthcareService vincula oferta; si es atributo propio del rol, extensión candidata. No confundir medio de consulta con tipo de sede. Terminología: MODALITY. Location (Sede):20: Fuente: Obligatorio; tipo: Lista múltiple. Modalidades de oferta por HealthcareService.location; no clasificar edificio como telemedicina; catálogo múltiple. Terminología: MODALITY. Servicios:11: Fuente: Obligatorio; tipo: Lista. Extensión candidata modalidad, preferir extensión nacional existente si contexto válido; no usar characteristic sin definición semántica. Terminología: MODALITY."
    },
    {
      "id" : "HealthcareService.extension:setting",
      "path" : "HealthcareService.extension",
      "sliceName" : "setting",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-setting-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extension:complexity",
      "path" : "HealthcareService.extension",
      "sliceName" : "complexity",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-complexity-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extension:complexity.value[x]",
      "path" : "HealthcareService.extension.value[x]",
      "short" : "Complejidad o capacidad resolutiva del servicio",
      "definition" : "Complejidad o capacidad resolutiva del servicio.",
      "comment" : "Servicios:12: Fuente: Condicional; tipo: Lista. Complejidad de servicio: no confundir nivel organizacional I-IV RDA con alta/media/baja; confirmar catálogo REPS. Terminología: LEVEL."
    },
    {
      "id" : "HealthcareService.extension:requiresOrder",
      "path" : "HealthcareService.extension",
      "sliceName" : "requiresOrder",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-order-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extension:requiresOrder.value[x]",
      "path" : "HealthcareService.extension.value[x]",
      "short" : "Indica si el acceso requiere orden clínica",
      "definition" : "Indica si el acceso requiere orden clínica.",
      "comment" : "Servicios:13: Fuente: Condicional; tipo: Booleano. ReferralMethod sólo tipo de remisión; booleano de orden requerida no equivalente, extensión candidata boolean en HealthcareService si regla estricta. Ruta candidata primaria para el booleano; referralMethod sólo como información adicional si hay un catálogo de remisiones."
    },
    {
      "id" : "HealthcareService.extension:requiresAuthorization",
      "path" : "HealthcareService.extension",
      "sliceName" : "requiresAuthorization",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/requires-authorization-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extension:requiresAuthorization.value[x]",
      "path" : "HealthcareService.extension.value[x]",
      "short" : "Indica si requiere autorización del asegurador",
      "definition" : "Indica si requiere autorización del asegurador.",
      "comment" : "Servicios:14: Fuente: Condicional; tipo: Booleano. Extensión candidata regla de autorización; no representa autorización individual, que sería proceso Claim/ClaimResponse o Task."
    },
    {
      "id" : "HealthcareService.identifier",
      "path" : "HealthcareService.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de oferta de servicios representada mediante HealthcareService.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.identifier.system",
      "path" : "HealthcareService.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de oferta de servicios representada mediante HealthcareService.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.identifier.value",
      "path" : "HealthcareService.identifier.value",
      "short" : "Código de habilitación del servicio",
      "definition" : "Código de habilitación del servicio.",
      "comment" : "Servicios:2: Fuente: Obligatorio; tipo: Número. Código habilitación del servicio, system REPS según definición; no usar CUPS como identificador de instancia.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.active",
      "path" : "HealthcareService.active",
      "short" : "Estado del servicio del maestro",
      "definition" : "Estado del servicio del maestro.",
      "comment" : "Servicios:3: Fuente: Condicional; tipo: Lista desplegable. Booleano del catálogo, no estado de ejecución.",
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.providedBy",
      "path" : "HealthcareService.providedBy",
      "short" : "Prestador de la oferta",
      "definition" : "Prestador de la oferta. Información de oferta de servicios representada mediante HealthcareService.providedBy.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.category",
      "path" : "HealthcareService.category",
      "short" : "Categoria o grupo del servicio del maestro",
      "definition" : "Categoria o grupo del servicio del maestro.",
      "comment" : "Servicios:4: Fuente: Condicional; tipo: Lista desplegable. Grupo de servicio, priorizar catálogo REPS cuando corresponda. Terminología: SERVICECATEGORY.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "preferred",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/GrupoServiciosCodigos"
      }
    },
    {
      "id" : "HealthcareService.type",
      "path" : "HealthcareService.type",
      "short" : "Codigo del servicio del maestro",
      "definition" : "Codigo del servicio del maestro.",
      "comment" : "Servicios:1: Fuente: Obligatorio; tipo: Texto. Nota matriz: Código CUPS. Catálogo de oferta según matriz CUPS; usar CodeableConcept para código de procedimiento ofertado; distinguir servicio habilitado REPS de procedimiento CUPS. Proyectar Procedure.code/ServiceRequest.code en evento. Terminología: CUPS.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/CUPSProcedureCodes"
      }
    },
    {
      "id" : "HealthcareService.specialty",
      "path" : "HealthcareService.specialty",
      "short" : "Especialidad del maestro",
      "definition" : "Especialidad del maestro.",
      "comment" : "Servicios:6: Fuente: Condicional; tipo: Lista desplegable. Especialidad de oferta, no profesional en sí. Terminología: SPECIALTY.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/c80-practice-codes"
      }
    },
    {
      "id" : "HealthcareService.location",
      "path" : "HealthcareService.location",
      "short" : "Sede donde se presta del maestro",
      "definition" : "Sede donde se presta del maestro.",
      "comment" : "Servicios:7: Fuente: Obligatorio; tipo: Referencia. Sede donde se ofrece; referencia Location; providedBy Organization.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.name",
      "path" : "HealthcareService.name",
      "short" : "Nombre de servicio del maestro",
      "definition" : "Nombre de servicio del maestro.",
      "comment" : "Servicios:5: Fuente: Obligatorio; tipo: Texto. Nombre del servicio, distinguir de display CUPS.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.comment",
      "path" : "HealthcareService.comment",
      "short" : "Descripción del maestro",
      "definition" : "Descripción del maestro.",
      "comment" : "Servicios:8: Fuente: Condicional; tipo: Texto. Descripción de oferta.",
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.extraDetails",
      "path" : "HealthcareService.extraDetails",
      "short" : "Información adicional del maestro",
      "definition" : "Información adicional del maestro.",
      "comment" : "Servicios:9: Fuente: Condicional; tipo: Texto. Detalles adicionales de acceso/prestación.",
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.coverageArea",
      "path" : "HealthcareService.coverageArea",
      "short" : "Área de coobertura del maestro",
      "definition" : "Área de coobertura del maestro.",
      "comment" : "Servicios:10: Fuente: Condicional; tipo: Texto. Reference(Location) para zona geográfica; no confundir con Coverage financiera.",
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.availableTime",
      "path" : "HealthcareService.availableTime",
      "short" : "Oferta de servicios · availableTime",
      "definition" : "Oferta de servicios · availableTime. Información de oferta de servicios representada mediante HealthcareService.availableTime.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "HealthcareService.availableTime.allDay",
      "path" : "HealthcareService.availableTime.allDay",
      "short" : "Indica disponibilidad continua de urgencias",
      "definition" : "Indica disponibilidad continua de urgencias.",
      "comment" : "Location (Sede):21: Fuente: Condicional; tipo: Booleano. Servicio de urgencias específico con disponibilidad todos los días; allDay=true por cada día, no necesariamente toda la sede."
    }]
  }
}

```
