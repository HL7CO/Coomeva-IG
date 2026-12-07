# Dispensación - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Dispensación - Coomeva 

**Usages:**

* Examples for this Profile: [MedicationDispense/medication-dispense-ejemplo-1](MedicationDispense-medication-dispense-ejemplo-1.md) and [MedicationDispense/medication-dispense-ejemplo-2](MedicationDispense-medication-dispense-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-medication-dispense-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationDispense](http://hl7.org/fhir/R4/medicationdispense.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationDispense](http://hl7.org/fhir/R4/medicationdispense.html) .

** Summary **

Mandatory: 2 elements(3 nested mandatory elements)
 Must-Support: 11 elements

**Structures**

This structure refers to these other structures:

* [Medicamento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva)](StructureDefinition-medication-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Prescripción - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva)](StructureDefinition-medication-request-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of MedicationDispense.medication[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [MedicationDispense](http://hl7.org/fhir/R4/medicationdispense.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationDispense](http://hl7.org/fhir/R4/medicationdispense.html) .

** Summary **

Mandatory: 2 elements(3 nested mandatory elements)
 Must-Support: 11 elements

**Structures**

This structure refers to these other structures:

* [Medicamento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva)](StructureDefinition-medication-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Prescripción - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva)](StructureDefinition-medication-request-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of MedicationDispense.medication[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-medication-dispense-coomeva.csv), [Excel](../StructureDefinition-medication-dispense-coomeva.xlsx), [Schematron](../StructureDefinition-medication-dispense-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "medication-dispense-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva",
  "version" : "0.1.0",
  "name" : "MedicationDispenseCoomeva",
  "title" : "Dispensación - Coomeva",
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
  "description" : "Entrega real de medicamento con prescripción autorizante, cantidad y fecha. Admite entregas parciales con identificadores propios.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nEntrega real de medicamento con prescripción autorizante, cantidad y fecha. Admite entregas parciales con identificadores propios.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
    "identity" : "rx-dispense-rmim",
    "uri" : "http://www.hl7.org/v3/PORX_RM020070UV",
    "name" : "V3 Pharmacy Dispense RMIM"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "MedicationDispense",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/MedicationDispense",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "MedicationDispense",
      "path" : "MedicationDispense",
      "constraint" : [{
        "key" : "coo-dispense",
        "severity" : "error",
        "human" : "La entrega no puede preceder la preparación de la dispensación.",
        "expression" : "whenPrepared.empty() or whenHandedOver.empty() or whenPrepared <= whenHandedOver",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva"
      },
      {
        "key" : "coo-dispense-completed",
        "severity" : "error",
        "human" : "Una dispensación completada registra fecha de entrega y cantidad real.",
        "expression" : "status = 'completed' implies (whenHandedOver.exists() and quantity.exists())",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva"
      }]
    },
    {
      "id" : "MedicationDispense.identifier",
      "path" : "MedicationDispense.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de dispensación representada mediante MedicationDispense.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.status",
      "path" : "MedicationDispense.status",
      "short" : "Estado del registro o evento",
      "definition" : "Estado del registro o evento. Información de dispensación representada mediante MedicationDispense.status.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.medication[x]",
      "path" : "MedicationDispense.medication[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Dispensación · medication[x]",
      "definition" : "Dispensación · medication[x]. Información de dispensación representada mediante MedicationDispense.medication[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.medication[x]:medicationReference",
      "path" : "MedicationDispense.medication[x]",
      "sliceName" : "medicationReference",
      "short" : "Dispensación · medicationReference",
      "definition" : "Dispensación · medicationReference. Información de dispensación representada mediante MedicationDispense.medicationReference.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva"]
      }]
    },
    {
      "id" : "MedicationDispense.medication[x]:medicationCodeableConcept",
      "path" : "MedicationDispense.medication[x]",
      "sliceName" : "medicationCodeableConcept",
      "short" : "Dispensación · medicationCodeableConcept",
      "definition" : "Dispensación · medicationCodeableConcept. Información de dispensación representada mediante MedicationDispense.medicationCodeableConcept.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/medication-codes-coomeva-vs"
      }
    },
    {
      "id" : "MedicationDispense.subject",
      "path" : "MedicationDispense.subject",
      "short" : "Paciente al que corresponde la información",
      "definition" : "Paciente al que corresponde la información. Información de dispensación representada mediante MedicationDispense.subject.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.context",
      "path" : "MedicationDispense.context",
      "short" : "Dispensación · context",
      "definition" : "Dispensación · context. Información de dispensación representada mediante MedicationDispense.context.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.performer",
      "path" : "MedicationDispense.performer",
      "short" : "Actor que realizó la actividad",
      "definition" : "Actor que realizó la actividad. Información de dispensación representada mediante MedicationDispense.performer.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.authorizingPrescription",
      "path" : "MedicationDispense.authorizingPrescription",
      "short" : "Dispensación · authorizingPrescription",
      "definition" : "Dispensación · authorizingPrescription. Información de dispensación representada mediante MedicationDispense.authorizingPrescription.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.quantity",
      "path" : "MedicationDispense.quantity",
      "short" : "Cantidad dispensada",
      "definition" : "Cantidad dispensada. Información de dispensación representada mediante MedicationDispense.quantity.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.quantity.value",
      "path" : "MedicationDispense.quantity.value",
      "short" : "Cantidad efectivamente dispensada",
      "definition" : "Cantidad efectivamente dispensada.",
      "comment" : "Medicamentos:17: Fuente: Condicional; tipo: Decimal. Cantidad entregada con unidad y código; no confundir cantidad prescrita; RDA GF revisar extensiones de cantidad y trazabilidad. Terminología: UCUM.",
      "min" : 1
    },
    {
      "id" : "MedicationDispense.quantity.system",
      "path" : "MedicationDispense.quantity.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de dispensación representada mediante MedicationDispense.quantity.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "MedicationDispense.quantity.code",
      "path" : "MedicationDispense.quantity.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de dispensación representada mediante MedicationDispense.quantity.code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "MedicationDispense.daysSupply",
      "path" : "MedicationDispense.daysSupply",
      "short" : "Dispensación · daysSupply",
      "definition" : "Dispensación · daysSupply. Información de dispensación representada mediante MedicationDispense.daysSupply.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.whenPrepared",
      "path" : "MedicationDispense.whenPrepared",
      "short" : "Dispensación · whenPrepared",
      "definition" : "Dispensación · whenPrepared. Información de dispensación representada mediante MedicationDispense.whenPrepared.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationDispense.whenHandedOver",
      "path" : "MedicationDispense.whenHandedOver",
      "short" : "Fecha de entrega por farmacia",
      "definition" : "Fecha de entrega por farmacia.",
      "comment" : "Medicamentos:16: Fuente: Condicional; tipo: Fecha. Fecha/hora de entrega real; authorizingPrescription enlaza MedicationRequest; múltiples dispensaciones parciales.",
      "mustSupport" : true
    }]
  }
}

```
