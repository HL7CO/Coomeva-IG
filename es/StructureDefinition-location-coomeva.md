# Sede - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Sede - Coomeva 

**Usages:**

* Refer to this Profile: [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md), [Oferta de servicios - Coomeva](StructureDefinition-healthcare-service-coomeva.md), [Estudio de imágenes - Coomeva](StructureDefinition-imaging-study-coomeva.md) and [Rol del profesional - Coomeva](StructureDefinition-practitioner-role-coomeva.md)
* Examples for this Profile: [Sede de ejemplo 1](Location-location-ejemplo-1.md) and [Sede de ejemplo 2](Location-location-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-location-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Location](http://hl7.org/fhir/R4/location.html) .

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Location](http://hl7.org/fhir/R4/location.html) .

** Summary **

Mandatory: 7 elements
 Must-Support: 20 elements

**Structures**

This structure refers to these other structures:

* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-operation-period-coomeva](StructureDefinition-location-operation-period-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva](StructureDefinition-address-zone-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Location.identifier

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Location](http://hl7.org/fhir/R4/location.html) .

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Location](http://hl7.org/fhir/R4/location.html) .

** Summary **

Mandatory: 7 elements
 Must-Support: 20 elements

**Structures**

This structure refers to these other structures:

* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**Extensions**

This structure refers to these extensions:

* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-operation-period-coomeva](StructureDefinition-location-operation-period-coomeva.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/address-zone-coomeva](StructureDefinition-address-zone-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Location.identifier

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-location-coomeva.csv), [Excel](../StructureDefinition-location-coomeva.xlsx), [Schematron](../StructureDefinition-location-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "location-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva",
  "version" : "0.1.0",
  "name" : "LocationCoomeva",
  "title" : "Sede - Coomeva",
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
  "description" : "Sede de atención con identificadores, ubicación territorial, horarios y periodo de operación.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSede de atención con identificadores, ubicación territorial, horarios y periodo de operación.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  "type" : "Location",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Location",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Location",
      "path" : "Location"
    },
    {
      "id" : "Location.extension",
      "path" : "Location.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de sede representada mediante Location.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Location.extension:operationPeriod",
      "path" : "Location.extension",
      "sliceName" : "operationPeriod",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-operation-period-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Location.extension:operationPeriod.value[x].start",
      "path" : "Location.extension.value[x].start",
      "short" : "Inicio de vigencia de la sede",
      "definition" : "Inicio de vigencia de la sede.",
      "comment" : "Location (Sede):23: Fuente: Condicional; tipo: Fecha. Extensión candidata periodo de operación; Location R4 no tiene period de operación; no usar identifier.period salvo vigencia de código."
    },
    {
      "id" : "Location.extension:operationPeriod.value[x].end",
      "path" : "Location.extension.value[x].end",
      "short" : "Fin de vigencia cuando aplique",
      "definition" : "Fin de vigencia cuando aplique.",
      "comment" : "Location (Sede):24: Fuente: Condicional; tipo: Fecha. Misma extensión Period; validar coherencia con status."
    },
    {
      "id" : "Location.identifier",
      "path" : "Location.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "rules" : "open"
      },
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de sede representada mediante Location.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 2,
      "mustSupport" : true
    },
    {
      "id" : "Location.identifier.system",
      "path" : "Location.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de sede representada mediante Location.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Location.identifier.value",
      "path" : "Location.identifier.value",
      "short" : "Código interno de la sede del maestro / Código REPS/habilitación aplicable / Identificador persistente de la sede / Código oficial de la sede",
      "definition" : "Código interno de la sede del maestro. Código REPS/habilitación aplicable. Identificador persistente de la sede. Código oficial de la sede.",
      "comment" : "Location (Sede):1: Fuente: Obligatorio; tipo: Texto. Namespace de sede interna; no confundir con código de prestador. Location (Sede):2: Fuente: Obligatorio; tipo: Número. Código de habilitación de sede, confirmar estructura y relación con REPS sede 18. CareDeliveryLocationRDA contempla slices REPS y NoREPS; validar discriminador y system en paquete fijado. Location (Sede):17: Fuente: Obligatorio; tipo: Texto. System propio persistente; revisar si coincide con código interno. Location (Sede):18: Fuente: Obligatorio; tipo: Texto. Identificador oficial de sede REPS; deduplicar con ítem 2 si equivalentes.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Location.identifier:institutional",
      "path" : "Location.identifier",
      "sliceName" : "institutional",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Location.identifier:institutional.system",
      "path" : "Location.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de sede representada mediante Location.identifier[institutional].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/location"
    },
    {
      "id" : "Location.identifier:reps",
      "path" : "Location.identifier",
      "sliceName" : "reps",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Location.identifier:reps.system",
      "path" : "Location.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de sede representada mediante Location.identifier[reps].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/NamingSystem/REPS"
    },
    {
      "id" : "Location.status",
      "path" : "Location.status",
      "short" : "Estado de la sede del maestro",
      "definition" : "Estado de la sede del maestro.",
      "comment" : "Location (Sede):3: Fuente: Condicional; tipo: Lista desplegable. Active/suspended/inactive; no usar active boolean en Location R4. CareDeliveryLocationRDA: status 1..1. Terminología: LOCATIONSTATUS.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Location.name",
      "path" : "Location.name",
      "short" : "Nombre de la sede del maestro",
      "definition" : "Nombre de la sede del maestro.",
      "comment" : "Location (Sede):4: Fuente: Obligatorio; tipo: Texto. Nombre de sede; proponer obligatorio.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Location.description",
      "path" : "Location.description",
      "short" : "Descripción de la sede del maestro",
      "definition" : "Descripción de la sede del maestro.",
      "comment" : "Location (Sede):5: Fuente: Condicional; tipo: Texto. Descripción operativa.",
      "mustSupport" : true
    },
    {
      "id" : "Location.type",
      "path" : "Location.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de sede representada mediante Location.type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Location.telecom",
      "path" : "Location.telecom",
      "short" : "Sede · telecom",
      "definition" : "Sede · telecom. Información de sede representada mediante Location.telecom.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Location.telecom.value",
      "path" : "Location.telecom.value",
      "short" : "Número de contacto. Debe manejarse como texto / Correo electronico del maestro / Sitio web del maestro",
      "definition" : "Número de contacto. Debe manejarse como texto. Correo electronico del maestro. Sitio web del maestro.",
      "comment" : "Location (Sede):12: Fuente: Condicional; tipo: Número. String; contacto sede. Location (Sede):13: Fuente: Condicional; tipo: Texto. Correo sede. Location (Sede):14: Fuente: Condicional; tipo: Texto. URL de sede."
    },
    {
      "id" : "Location.address",
      "path" : "Location.address",
      "short" : "Sede · address",
      "definition" : "Sede · address. Información de sede representada mediante Location.address.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Location.address.extension",
      "path" : "Location.address.extension",
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de sede representada mediante Location.address.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Location.address.extension:zone",
      "path" : "Location.address.extension",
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
      "id" : "Location.address.extension:zone.value[x]",
      "path" : "Location.address.extension.value[x]",
      "short" : "Clasificación territorial de la sede",
      "definition" : "Clasificación territorial de la sede.",
      "comment" : "Location (Sede):19: Fuente: Condicional; tipo: Lista. RDA ResidenceZone sólo si contexto permite Location.address; si no, extensión candidata territorial. Terminología: ZONE."
    },
    {
      "id" : "Location.address.line",
      "path" : "Location.address.line",
      "short" : "Dirección del maestro",
      "definition" : "Dirección del maestro.",
      "comment" : "Location (Sede):7: Fuente: Condicional; tipo: Texto. Dirección física; sede virtual requiere modelado de servicio, no dirección ficticia."
    },
    {
      "id" : "Location.address.city.extension",
      "path" : "Location.address.city.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de sede representada mediante Location.address.city.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Location.address.city.extension:municipality",
      "path" : "Location.address.city.extension",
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
      "id" : "Location.address.city.extension:municipality.value[x]",
      "path" : "Location.address.city.extension.value[x]",
      "short" : "Ciudad del maestro",
      "definition" : "Ciudad del maestro.",
      "comment" : "Location (Sede):9: Fuente: Condicional; tipo: Lista desplegable. Usar extensión DIVIPOLA en city si contexto compatible. Terminología: MUNI."
    },
    {
      "id" : "Location.address.state.extension",
      "path" : "Location.address.state.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de sede representada mediante Location.address.state.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Location.address.state.extension:department",
      "path" : "Location.address.state.extension",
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
      "id" : "Location.address.state.extension:department.value[x]",
      "path" : "Location.address.state.extension.value[x]",
      "short" : "Departamento del maestro",
      "definition" : "Departamento del maestro.",
      "comment" : "Location (Sede):8: Fuente: Condicional; tipo: Lista desplegable. Usar extensión DIVIPOLA en state si contexto compatible; string para nombre. Terminología: DEPT."
    },
    {
      "id" : "Location.address.postalCode",
      "path" : "Location.address.postalCode",
      "short" : "Código postal del maestro",
      "definition" : "Código postal del maestro.",
      "comment" : "Location (Sede):11: Fuente: Condicional; tipo: Texto. String, no número; no inferir si desconocido."
    },
    {
      "id" : "Location.address.country",
      "path" : "Location.address.country",
      "short" : "Pais del maestro",
      "definition" : "Pais del maestro.",
      "comment" : "Location (Sede):10: Fuente: Condicional; tipo: Lista desplegable. Código/nombre según regla común; extensión codificada si aplicable. Terminología: COUNTRY."
    },
    {
      "id" : "Location.address.country.extension",
      "path" : "Location.address.country.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de sede representada mediante Location.address.country.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Location.address.country.extension:countryCode",
      "path" : "Location.address.country.extension",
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
      "id" : "Location.physicalType",
      "path" : "Location.physicalType",
      "short" : "Tipo de ubicación del maestro",
      "definition" : "Tipo de ubicación del maestro.",
      "comment" : "Location (Sede):6: Fuente: Condicional; tipo: Lista desplegable. Tipo físico (edificio, ala, sala, etc.); si tipo funcional usar Location.type; aclarar catálogo. Terminología: PHYSICALTYPE.",
      "mustSupport" : true
    },
    {
      "id" : "Location.position",
      "path" : "Location.position",
      "short" : "Sede · position",
      "definition" : "Sede · position. Información de sede representada mediante Location.position.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Location.managingOrganization",
      "path" : "Location.managingOrganization",
      "short" : "Organización responsable",
      "definition" : "Organización responsable. Información de sede representada mediante Location.managingOrganization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Location.hoursOfOperation",
      "path" : "Location.hoursOfOperation",
      "short" : "Sede · hoursOfOperation",
      "definition" : "Sede · hoursOfOperation. Información de sede representada mediante Location.hoursOfOperation.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-all-day",
        "severity" : "error",
        "human" : "Un horario de día completo no incluye horas de apertura o cierre.",
        "expression" : "allDay.empty() or allDay != true or (openingTime.empty() and closingTime.empty())",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Location.hoursOfOperation.daysOfWeek",
      "path" : "Location.hoursOfOperation.daysOfWeek",
      "short" : "Horario detallado por día, evitando solo apertura/cierre general",
      "definition" : "Horario detallado por día, evitando solo apertura/cierre general.",
      "comment" : "Location (Sede):22: Fuente: Condicional; tipo: Estructurado. Agrupar por intervalos; openingTime/closingTime/allDay del mismo backbone; evitar conflicto con ítems 15-16. Terminología: DAY."
    },
    {
      "id" : "Location.hoursOfOperation.openingTime",
      "path" : "Location.hoursOfOperation.openingTime",
      "short" : "Hora de apertura del maestro",
      "definition" : "Hora de apertura del maestro.",
      "comment" : "Location (Sede):15: Fuente: Condicional; tipo: Hora. Hora local, asociada a días; no enviar en allDay=true."
    },
    {
      "id" : "Location.hoursOfOperation.closingTime",
      "path" : "Location.hoursOfOperation.closingTime",
      "short" : "Hora de cierre del maestro",
      "definition" : "Hora de cierre del maestro.",
      "comment" : "Location (Sede):16: Fuente: Condicional; tipo: Hora. Hora local; contemplar intervalos que cruzan medianoche."
    }]
  }
}

```
