# Prescripción - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Prescripción - Coomeva 

**Usages:**

* Refer to this Profile: [Administración de medicamento - Coomeva](StructureDefinition-medication-administration-coomeva.md) and [Dispensación - Coomeva](StructureDefinition-medication-dispense-coomeva.md)
* Examples for this Profile: [MedicationRequest/medication-request-ejemplo-1](MedicationRequest-medication-request-ejemplo-1.md) and [MedicationRequest/medication-request-ejemplo-2](MedicationRequest-medication-request-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-medication-request-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationRequest](http://hl7.org/fhir/R4/medicationrequest.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationRequest](http://hl7.org/fhir/R4/medicationrequest.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 13 elements

**Structures**

This structure refers to these other structures:

* [Medicamento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva)](StructureDefinition-medication-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [SimpleQuantity (http://hl7.org/fhir/StructureDefinition/SimpleQuantity)](http://hl7.org/fhir/R4/datatypes.html#SimpleQuantity)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of MedicationRequest.medication[x]
* The element 1 is sliced based on the value of MedicationRequest.dosageInstruction.timing.repeat.bounds[x]
* The element 1 is sliced based on the value of MedicationRequest.dosageInstruction.doseAndRate.dose[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [MedicationRequest](http://hl7.org/fhir/R4/medicationrequest.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [MedicationRequest](http://hl7.org/fhir/R4/medicationrequest.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 13 elements

**Structures**

This structure refers to these other structures:

* [Medicamento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva)](StructureDefinition-medication-coomeva.md)
* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [SimpleQuantity (http://hl7.org/fhir/StructureDefinition/SimpleQuantity)](http://hl7.org/fhir/R4/datatypes.html#SimpleQuantity)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of MedicationRequest.medication[x]
* The element 1 is sliced based on the value of MedicationRequest.dosageInstruction.timing.repeat.bounds[x]
* The element 1 is sliced based on the value of MedicationRequest.dosageInstruction.doseAndRate.dose[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-medication-request-coomeva.csv), [Excel](../StructureDefinition-medication-request-coomeva.xlsx), [Schematron](../StructureDefinition-medication-request-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "medication-request-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva",
  "version" : "0.1.0",
  "name" : "MedicationRequestCoomeva",
  "title" : "Prescripción - Coomeva",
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
  "description" : "Orden de un medicamento con estado real, prescriptor y pauta. Conserva CUM y granularidad del producto sin equivalencia automática a IUM.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nOrden de un medicamento con estado real, prescriptor y pauta. Conserva CUM y granularidad del producto sin equivalencia automática a IUM.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "script10.6",
    "uri" : "http://ncpdp.org/SCRIPT10_6",
    "name" : "Mapping to NCPDP SCRIPT 10.6"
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
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "MedicationRequest",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/MedicationRequest",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "MedicationRequest",
      "path" : "MedicationRequest"
    },
    {
      "id" : "MedicationRequest.identifier",
      "path" : "MedicationRequest.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de prescripción representada mediante MedicationRequest.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.identifier.system",
      "path" : "MedicationRequest.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de prescripción representada mediante MedicationRequest.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.identifier.value",
      "path" : "MedicationRequest.identifier.value",
      "short" : "Identificador único de la prescripción",
      "definition" : "Identificador único de la prescripción.",
      "comment" : "Medicamentos:1: Fuente: Obligatorio; tipo: Texto. Identificador persistente de prescripción; una orden por medicamento; vincular dispensaciones.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.status",
      "path" : "MedicationRequest.status",
      "short" : "Activa, suspendida, completada, cancelada",
      "definition" : "Activa, suspendida, completada, cancelada.",
      "comment" : "Medicamentos:15: Fuente: Obligatorio; tipo: Lista. Active/on-hold/completed/cancelled/stopped según estado; intent obligatorio R4, order para prescripción efectiva. RDA status=active e intent=order fijos; otros estados permanecen en el perfil operacional. Terminología: MEDREQSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.intent",
      "path" : "MedicationRequest.intent",
      "short" : "Intención de la solicitud",
      "definition" : "Intención de la solicitud. Información de prescripción representada mediante MedicationRequest.intent.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternCode" : "order"
    },
    {
      "id" : "MedicationRequest.medication[x]",
      "path" : "MedicationRequest.medication[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Prescripción · medication[x]",
      "definition" : "Prescripción · medication[x]. Información de prescripción representada mediante MedicationRequest.medication[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.medication[x]:medicationReference",
      "path" : "MedicationRequest.medication[x]",
      "sliceName" : "medicationReference",
      "short" : "Prescripción · medicationReference",
      "definition" : "Prescripción · medicationReference. Información de prescripción representada mediante MedicationRequest.medicationReference.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva"]
      }]
    },
    {
      "id" : "MedicationRequest.medication[x]:medicationCodeableConcept",
      "path" : "MedicationRequest.medication[x]",
      "sliceName" : "medicationCodeableConcept",
      "short" : "Medicamento prescrito",
      "definition" : "Medicamento prescrito.",
      "comment" : "Medicamentos:5: Fuente: Obligatorio; tipo: Texto/código. Medicamento prescrito; principio activo distinto de producto comercial. Si Medication referenciado, code y ingredient.itemCodeableConcept; validar alternativa admitida por RDA. Terminología: IUM, ATC.",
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
      "id" : "MedicationRequest.medication[x]:medicationCodeableConcept.coding",
      "path" : "MedicationRequest.medication[x].coding",
      "short" : "Código cums",
      "definition" : "Código cums.",
      "comment" : "Medicamentos:4: Fuente: Obligatorio; tipo: Código. CUM de origen y RDA prioriza IUM; mapear mediante catálogo oficial, nunca equiparar códigos sin equivalencia. Alternativa medication.ofType(Reference) a Medication.code si perfil permite. RDA prescripción MedicationRequestRDA v1.0.3 exige bindings a IUMPrimerNivelCodes y MipresDCI en slices respectivos; IUM completo no sustituye el primer nivel cuando se exige. Terminología: CUM, IUM."
    },
    {
      "id" : "MedicationRequest.subject",
      "path" : "MedicationRequest.subject",
      "short" : "Paciente al que se prescribe",
      "definition" : "Paciente al que se prescribe.",
      "comment" : "Medicamentos:2: Fuente: Obligatorio; tipo: Referencia. Reference Patient; no confundir beneficiario con titular.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.encounter",
      "path" : "MedicationRequest.encounter",
      "short" : "Consulta asociada",
      "definition" : "Consulta asociada.",
      "comment" : "Medicamentos:3: Fuente: Condicional; tipo: Referencia. Encuentro asociado; no copiar texto de consulta.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.authoredOn",
      "path" : "MedicationRequest.authoredOn",
      "short" : "Fecha de emisión de la solicitud",
      "definition" : "Fecha de emisión de la solicitud. Información de prescripción representada mediante MedicationRequest.authoredOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.requester",
      "path" : "MedicationRequest.requester",
      "short" : "Profesional que prescribe",
      "definition" : "Profesional que prescribe.",
      "comment" : "Medicamentos:14: Fuente: Obligatorio; tipo: Referencia. Prescriptor Practitioner/PractitionerRole, proponer 1..1; no confundir con dispensador.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.reasonCode",
      "path" : "MedicationRequest.reasonCode",
      "short" : "Diagnóstico o motivo de uso",
      "definition" : "Diagnóstico o motivo de uso.",
      "comment" : "Medicamentos:13: Fuente: Condicional; tipo: Texto/código. Indicación codificada o reasonReference a Condition/Observation; texto clínico si no codificado; distinguir indicación del diagnóstico. RDA MedicationRequest.reasonCode binding required RIPSFinalidadConsultaVersion2Codigos; finalidad de consulta no es diagnóstico. Conservar ambos conceptos mediante reasonReference/estructura operacional y proyección específica. Terminología: ICD10, CLINICAL, PURPOSE.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.reasonReference",
      "path" : "MedicationRequest.reasonReference",
      "short" : "Prescripción · reasonReference",
      "definition" : "Prescripción · reasonReference. Información de prescripción representada mediante MedicationRequest.reasonReference.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.dosageInstruction",
      "path" : "MedicationRequest.dosageInstruction",
      "short" : "Prescripción · dosageInstruction",
      "definition" : "Prescripción · dosageInstruction. Información de prescripción representada mediante MedicationRequest.dosageInstruction.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "MedicationRequest.dosageInstruction.timing",
      "path" : "MedicationRequest.dosageInstruction.timing",
      "short" : "Frecuencia indicada",
      "definition" : "Frecuencia indicada.",
      "comment" : "Medicamentos:10: Fuente: Condicional; tipo: Texto/código. Timing.repeat.frequency/period/periodUnit o timing.code; conservar texto dosageInstruction.text si fuente no estructurada; no inferir frecuencia ambigua. Terminología: TIMING."
    },
    {
      "id" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]",
      "path" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]:boundsPeriod",
      "path" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]",
      "sliceName" : "boundsPeriod",
      "short" : "Prescripción · dosageInstruction.timing.repeat.boundsPeriod",
      "definition" : "Prescripción · dosageInstruction.timing.repeat.boundsPeriod. Información de prescripción representada mediante MedicationRequest.dosageInstruction.timing.repeat.boundsPeriod.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Period"
      }],
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"
      }]
    },
    {
      "id" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]:boundsPeriod.start",
      "path" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x].start",
      "short" : "Inicio previsto/real",
      "definition" : "Inicio previsto/real.",
      "comment" : "Medicamentos:11: Fuente: Condicional; tipo: Fecha. Inicio previsto; fecha real de administración corresponde a MedicationAdministration.effective."
    },
    {
      "id" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x]:boundsPeriod.end",
      "path" : "MedicationRequest.dosageInstruction.timing.repeat.bounds[x].end",
      "short" : "Fin o duración prevista",
      "definition" : "Fin o duración prevista.",
      "comment" : "Medicamentos:12: Fuente: Condicional; tipo: Fecha/Texto. Fin previsto; duración alternativa bounds.ofType(Duration) 0..1; no usar dispenseRequest.validityPeriod para duración del tratamiento."
    },
    {
      "id" : "MedicationRequest.dosageInstruction.route",
      "path" : "MedicationRequest.dosageInstruction.route",
      "short" : "Vía de administración",
      "definition" : "Vía de administración.",
      "comment" : "Medicamentos:9: Fuente: Condicional; tipo: Lista. Vía de administración codificada; distinguir de forma farmacéutica. Terminología: ROUTE.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/VADCodigos"
      }
    },
    {
      "id" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]",
      "path" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]:doseQuantity",
      "path" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]",
      "sliceName" : "doseQuantity",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Quantity",
        "profile" : ["http://hl7.org/fhir/StructureDefinition/SimpleQuantity"]
      }]
    },
    {
      "id" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]:doseQuantity.value",
      "path" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x].value",
      "short" : "Cantidad por administración",
      "definition" : "Cantidad por administración.",
      "comment" : "Medicamentos:7: Fuente: Condicional; tipo: Decimal/Texto. Cantidad por administración; si rango usar Range o texto clínico sólo cuando no estructurable; no confundir con cantidad dispensada."
    },
    {
      "id" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x]:doseQuantity.unit",
      "path" : "MedicationRequest.dosageInstruction.doseAndRate.dose[x].unit",
      "short" : "Unidad de la dosis",
      "definition" : "Unidad de la dosis.",
      "comment" : "Medicamentos:8: Fuente: Condicional; tipo: Texto. Unidad legible, code y system UCUM cuando aplique; para tabletas usar catálogo de unidades autorizado, no asumir mg. RDA dosageInstruction.doseAndRate:UMM.dose[x].code tiene binding required a UMMCodigos; separar UCUM operacional del formato nacional si no equivalen. Terminología: UCUM, UMM."
    },
    {
      "id" : "MedicationRequest.dispenseRequest",
      "path" : "MedicationRequest.dispenseRequest",
      "short" : "Prescripción · dispenseRequest",
      "definition" : "Prescripción · dispenseRequest. Información de prescripción representada mediante MedicationRequest.dispenseRequest.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    }]
  }
}

```
