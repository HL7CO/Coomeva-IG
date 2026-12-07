# Encuentro asistencial - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Encuentro asistencial - Coomeva 

**Usages:**

* Derived from this Profile: [Encuentro ambulatorio - Coomeva](StructureDefinition-encounter-ambulatory-coomeva.md), [Encuentro de urgencias - Coomeva](StructureDefinition-encounter-emergency-coomeva.md) and [Encuentro hospitalario - Coomeva](StructureDefinition-encounter-hospitalization-coomeva.md)
* Refer to this Profile: [Procedimiento - Coomeva](StructureDefinition-procedure-coomeva.md)
* Examples for this Profile: [Encounter/encounter-ejemplo-1](Encounter-encounter-ejemplo-1.md) and [Encounter/encounter-ejemplo-2](Encounter-encounter-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-encounter-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Encounter](http://hl7.org/fhir/R4/encounter.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Encounter](http://hl7.org/fhir/R4/encounter.html) .

** Summary **

Mandatory: 14 elements
 Must-Support: 19 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [Diagnóstico y problema - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva)](StructureDefinition-condition-coomeva.md)
* [Procedimiento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva)](StructureDefinition-procedure-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Encounter.type
* The element 1 is sliced based on the value of Encounter.participant

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Encounter](http://hl7.org/fhir/R4/encounter.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Encounter](http://hl7.org/fhir/R4/encounter.html) .

** Summary **

Mandatory: 14 elements
 Must-Support: 19 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva)](StructureDefinition-practitioner-coomeva.md)
* [Rol del profesional - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva)](StructureDefinition-practitioner-role-coomeva.md)
* [Diagnóstico y problema - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva)](StructureDefinition-condition-coomeva.md)
* [Procedimiento - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva)](StructureDefinition-procedure-coomeva.md)
* [Sede - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva)](StructureDefinition-location-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Encounter.type
* The element 1 is sliced based on the value of Encounter.participant

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-encounter-coomeva.csv), [Excel](../StructureDefinition-encounter-coomeva.xlsx), [Schematron](../StructureDefinition-encounter-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "encounter-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva",
  "version" : "0.1.0",
  "name" : "EncounterCoomeva",
  "title" : "Encuentro asistencial - Coomeva",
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
  "description" : "Encuentro operacional con ciclo de vida completo, paciente, prestador y sede. La proyección a documentos RDA requiere validar separadamente el perfil nacional correspondiente.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nEncuentro operacional con ciclo de vida completo, paciente, prestador y sede. La proyección a documentos RDA requiere validar separadamente el perfil nacional correspondiente.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Encounter",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Encounter",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Encounter",
      "path" : "Encounter",
      "constraint" : [{
        "key" : "coo-encounter-end",
        "severity" : "error",
        "human" : "Un encuentro finalizado debe tener fecha de egreso real.",
        "expression" : "status = 'finished' implies period.end.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"
      }]
    },
    {
      "id" : "Encounter.identifier",
      "path" : "Encounter.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de encuentro asistencial representada mediante Encounter.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.identifier.system",
      "path" : "Encounter.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de encuentro asistencial representada mediante Encounter.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.identifier.value",
      "path" : "Encounter.identifier.value",
      "short" : "Identificador persistente del evento de atención / Identificador del episodio de urgencias/hospitalización",
      "definition" : "Identificador persistente del evento de atención. Identificador del episodio de urgencias/hospitalización.",
      "comment" : "Consulta:1: Fuente: Obligatorio; tipo: Texto. Identificador persistente de consulta; evitar duplicarlo con EpisodeOfCare o ID REST. Urg_Hospitalizacion:1: Fuente: Obligatorio; tipo: Texto. ID episodio asistencial; EpisodeOfCare sólo si agrupa varios encuentros; distinguir urgencias y hospitalización y enlazar partOf si corresponde.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.status",
      "path" : "Encounter.status",
      "short" : "Planificado, en curso, finalizado, cancelado",
      "definition" : "Planificado, en curso, finalizado, cancelado.",
      "comment" : "Consulta:16: Fuente: Obligatorio; tipo: Lista. Planned/in-progress/finished/cancelled; no usar completed de Procedure. EncounterAmbulatoryRDA fija finished; no derivar el ciclo operacional completo de ese padre. Terminología: ENCSTATUS.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.class",
      "path" : "Encounter.class",
      "short" : "Consulta externa, urgencias, hospitalización, apoyo diagnóstico u otra / Urgencias, observación, hospitalización, UCI",
      "definition" : "Consulta externa, urgencias, hospitalización, apoyo diagnóstico u otra. Urgencias, observación, hospitalización, UCI.",
      "comment" : "Consulta:5: Fuente: Obligatorio; tipo: Lista. Ámbito de atención, Coding ActEncounterCode; RDA perfiles distintos según ámbito; apoyo diagnóstico requiere definir contexto. Terminología: ENCCLASS. Urg_Hospitalizacion:3: Fuente: Obligatorio; tipo: Lista. EMER/IMP/OBSENC según contexto; UCI es ubicación o nivel de cuidado, no necesariamente clase independiente; perfiles RDA urgencias/hospitalización. Terminología: ENCCLASS.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.type",
      "path" : "Encounter.type",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "$this"
        }],
        "rules" : "open"
      },
      "short" : "Presencial, virtual/telemedicina, domiciliaria",
      "definition" : "Presencial, virtual/telemedicina, domiciliaria.",
      "comment" : "Consulta:6: Fuente: Obligatorio; tipo: Lista. Modalidad en tipo de encuentro si semántica y slicing RDA lo permiten; revisar extensión específica de modalidad en RDA; no confundir class (ámbito) con modalidad. RDA EncounterAmbulatoryRDA type:encounterModality 1..1 con ColombianTechModalityCodes. No requiere una extensión nueva. Terminología: MODALITY.",
      "min" : 1
    },
    {
      "id" : "Encounter.type:modality",
      "path" : "Encounter.type",
      "sliceName" : "modality",
      "short" : "Encuentro asistencial · type[modality]",
      "definition" : "Encuentro asistencial · type[modality]. Información de encuentro asistencial representada mediante Encounter.type[modality].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianTechModalityCodes"
      }
    },
    {
      "id" : "Encounter.type:modality.coding.system",
      "path" : "Encounter.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de encuentro asistencial representada mediante Encounter.type[modality].coding.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality"
    },
    {
      "id" : "Encounter.priority",
      "path" : "Encounter.priority",
      "short" : "Electiva, prioritaria, urgencia, demanda espontánea / Programada, prioritaria, espontánea, urgencia",
      "definition" : "Electiva, prioritaria, urgencia, demanda espontánea. Programada, prioritaria, espontánea, urgencia.",
      "comment" : "Servicios:15: Fuente: Condicional; tipo: Lista. Tipo de atención del acto; si política de acceso del catálogo, HealthcareService.characteristic/eligibility o extensión según significado; no confundir con modalidad. Terminología: PRIORITYCARE. Laboratorios:4: Fuente: Condicional; tipo: Lista. Nota matriz: Atención de donde se generó el laboratorio. Atención de origen; enlazar Observation.encounter/ServiceRequest.encounter; no duplicar categoría clínica. Terminología: PRIORITYCARE. Consulta:7: Fuente: Condicional; tipo: Lista. Carácter de atención: prioritaria/urgente no equivale a programada/espontánea; homologar separadamente si necesario; revisar RDA. Terminología: PRIORITYCARE.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.subject",
      "path" : "Encounter.subject",
      "short" : "Paciente asociado al evento / Paciente asociado",
      "definition" : "Paciente asociado al evento. Paciente asociado.",
      "comment" : "Consulta:2: Fuente: Obligatorio; tipo: Referencia. Reference Patient; proponer obligatorio. Urg_Hospitalizacion:2: Fuente: Obligatorio; tipo: Referencia. Paciente; proponer obligatorio.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Encounter.episodeOfCare",
      "path" : "Encounter.episodeOfCare",
      "short" : "Programa de gestión de riesgo asociado al evento",
      "definition" : "Programa de gestión de riesgo asociado al evento.",
      "comment" : "Consulta:14: Fuente: Condicional; tipo: Lista. Reference EpisodeOfCare para seguimiento de programa y organización; EpisodeOfCare.type codificado; CarePlan si plan asistencial, no texto libre como id.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.participant",
      "path" : "Encounter.participant",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "type"
        }],
        "rules" : "open"
      },
      "short" : "Encuentro asistencial · participant",
      "definition" : "Encuentro asistencial · participant. Información de encuentro asistencial representada mediante Encounter.participant.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.participant.type",
      "path" : "Encounter.participant.type",
      "short" : "Rol desempeñado: tratante, ordenante, interconsultante, ejecutor, validador",
      "definition" : "Rol desempeñado: tratante, ordenante, interconsultante, ejecutor, validador.",
      "comment" : "Profesionales:23: Fuente: Condicional; tipo: Lista. Rol de participación en el acto asistencial; PractitionerRole.code si rol estable; para ordenante/validador usar además requester/performer del recurso del evento. Terminología: PARTICIPANT."
    },
    {
      "id" : "Encounter.participant.individual",
      "path" : "Encounter.participant.individual",
      "short" : "Profesional responsable de la atención",
      "definition" : "Profesional responsable de la atención.",
      "comment" : "Consulta:9: Fuente: Obligatorio; tipo: Referencia. Reference Practitioner o PractitionerRole; participante tratante identificado con type; proponer requerido en slice tratante.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"]
      }]
    },
    {
      "id" : "Encounter.participant:attending",
      "path" : "Encounter.participant",
      "sliceName" : "attending",
      "min" : 1,
      "max" : "*",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.participant:attending.type",
      "path" : "Encounter.participant.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de encuentro asistencial representada mediante Encounter.participant[attending].type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
          "code" : "ATND"
        }]
      }
    },
    {
      "id" : "Encounter.participant:attending.individual",
      "path" : "Encounter.participant.individual",
      "short" : "Encuentro asistencial · participant[attending].individual",
      "definition" : "Encuentro asistencial · participant[attending].individual. Información de encuentro asistencial representada mediante Encounter.participant[attending].individual.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.period",
      "path" : "Encounter.period",
      "short" : "No solicitar como fuente primaria; calcular entre ingreso y egreso",
      "definition" : "No solicitar como fuente primaria; calcular entre ingreso y egreso.",
      "comment" : "Urg_Hospitalizacion:10: Fuente: No solicitar / Derivar; tipo: Derivado. Nota matriz: Derivar para evitar inconsistencias.. Derivado de start/end según regla de estancia (días calendario o horas/24); Encounter.length 0..1 puede representar duración, no dato maestro independiente; no inventar egreso.",
      "min" : 1,
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"
      }],
      "mustSupport" : true
    },
    {
      "id" : "Encounter.period.start",
      "path" : "Encounter.period.start",
      "short" : "Inicio efectivo de la atención / Ingreso al episodio",
      "definition" : "Inicio efectivo de la atención. Ingreso al episodio.",
      "comment" : "Consulta:3: Fuente: Obligatorio; tipo: Fecha-hora. Inicio efectivo, no fecha programada; usar Appointment separado si planificación. Urg_Hospitalizacion:4: Fuente: Obligatorio; tipo: Fecha-hora. Fecha ingreso efectiva; no inicio de triage si distinto.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.period.end",
      "path" : "Encounter.period.end",
      "short" : "Fin efectivo de la atención / Egreso del episodio",
      "definition" : "Fin efectivo de la atención. Egreso del episodio.",
      "comment" : "Consulta:4: Fuente: Condicional; tipo: Fecha-hora. Fin efectivo; coherencia con status; no exigir en progreso. Urg_Hospitalizacion:5: Fuente: Condicional; tipo: Fecha-hora. Fecha egreso real; obligatorio condicional al finalizar."
    },
    {
      "id" : "Encounter.reasonCode",
      "path" : "Encounter.reasonCode",
      "short" : "Razón principal por la cual consulta el paciente",
      "definition" : "Razón principal por la cual consulta el paciente.",
      "comment" : "Consulta:8: Fuente: Condicional; tipo: Texto/codificado. Motivo narrativo en text y codificado cuando posible; reasonReference si Condition u Observation existente; no diagnóstico obligatorio por motivo. Terminología: CLINICAL.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.diagnosis",
      "path" : "Encounter.diagnosis",
      "short" : "Encuentro asistencial · diagnosis",
      "definition" : "Encuentro asistencial · diagnosis. Información de encuentro asistencial representada mediante Encounter.diagnosis.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.diagnosis.condition",
      "path" : "Encounter.diagnosis.condition",
      "short" : "Diagnóstico principal al ingreso / Diagnóstico principal al egreso",
      "definition" : "Diagnóstico principal al ingreso. Diagnóstico principal al egreso.",
      "comment" : "Urg_Hospitalizacion:7: Fuente: Condicional; tipo: Referencia/código. Reference Condition; diagnosis.use y rank identifican rol de ingreso; si código solo, crear Condition con subject y code, no texto como referencia. Terminología: ICD10, DIAGROLE. Urg_Hospitalizacion:8: Fuente: Condicional; tipo: Referencia/código. Referencia a Condition y rol/rank de egreso; puede ser misma Condition con participaciones distintas; revisar slicing RDA para diagnóstico principal. Terminología: ICD10, DIAGROLE.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva",
        "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"]
      }]
    },
    {
      "id" : "Encounter.diagnosis.use",
      "path" : "Encounter.diagnosis.use",
      "short" : "Principal, secundario, relacionado, antecedente/problema",
      "definition" : "Principal, secundario, relacionado, antecedente/problema.",
      "comment" : "Diagnosticos:5: Fuente: Condicional; tipo: Lista. Principal/secundario depende del encuentro; Encounter.diagnosis.condition referencia Condition y rank 0..1; antecedente/problema en Condition.category (no diagnosis.use) y perfil ConditionStatementRDA; revisar slice/extension RDA del tipo diagnóstico. Terminología: DIAGROLE."
    },
    {
      "id" : "Encounter.hospitalization",
      "path" : "Encounter.hospitalization",
      "short" : "Encuentro asistencial · hospitalization",
      "definition" : "Encuentro asistencial · hospitalization. Información de encuentro asistencial representada mediante Encounter.hospitalization.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Encounter.hospitalization.admitSource",
      "path" : "Encounter.hospitalization.admitSource",
      "short" : "Origen: red externa, centro propio, demanda espontánea, remitido, programa, etc",
      "definition" : "Origen: red externa, centro propio, demanda espontánea, remitido, programa, etc.",
      "comment" : "Consulta:13: Fuente: Condicional; tipo: Lista. Sólo si origen corresponde fuente de ingreso; para remisión usar basedOn/ServiceRequest, red o programa referenciado; no forzar hospitalization en consulta ordinaria; extensión candidata si origen administrativo no representable. Terminología: ADMITSOURCE."
    },
    {
      "id" : "Encounter.hospitalization.destination",
      "path" : "Encounter.hospitalization.destination",
      "short" : "Domicilio, hospitalización domiciliaria, otra institución, etc",
      "definition" : "Domicilio, hospitalización domiciliaria, otra institución, etc.",
      "comment" : "Urg_Hospitalizacion:12: Fuente: Condicional; tipo: Lista. Referencia Location u Organization si destino identificado; disposición categórica dischargeDisposition; no inventar entidad para domicilio genérico. Terminología: DISCHARGE."
    },
    {
      "id" : "Encounter.hospitalization.dischargeDisposition",
      "path" : "Encounter.hospitalization.dischargeDisposition",
      "short" : "Casa, hospitalización, UCI, remisión, control, fallecimiento, etc / Vivo, fallecido, traslado, alta voluntaria u otra",
      "definition" : "Casa, hospitalización, UCI, remisión, control, fallecimiento, etc. Vivo, fallecido, traslado, alta voluntaria u otra.",
      "comment" : "Consulta:15: Fuente: Condicional; tipo: Lista. Destino del acto según disposición de egreso si aplicable; remisión mediante ServiceRequest y hospitalización mediante nuevo Encounter; para ambulación revisar modelo RDA. Terminología: DISCHARGE. Urg_Hospitalizacion:11: Fuente: Condicional; tipo: Lista. Condición de egreso mezcla estado vital, disposición y traslado; fallecido también Patient.deceased si confirmado; separar de destino; no usar active como vital. Terminología: DISCHARGE."
    },
    {
      "id" : "Encounter.location",
      "path" : "Encounter.location",
      "short" : "Sede o ubicación",
      "definition" : "Sede o ubicación. Información de encuentro asistencial representada mediante Encounter.location.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Encounter.location.location",
      "path" : "Encounter.location.location",
      "short" : "Lugar donde ocurrió la atención / Indica uso de UCI durante el episodio",
      "definition" : "Lugar donde ocurrió la atención. Indica uso de UCI durante el episodio.",
      "comment" : "Consulta:12: Fuente: Obligatorio; tipo: Referencia. Dentro de location 0..*; Reference Location sede y periodo/status si cambia durante acto; proponer 1..*. Urg_Hospitalizacion:9: Fuente: Condicional; tipo: Booleano. Derivar ingreso UCI de existencia de location correspondiente con period; registrar unidad/cuidado y periodo; si sólo booleano sin evento, extensión candidata tras validar requerimiento. Terminología: PHYSICALTYPE.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"]
      }]
    },
    {
      "id" : "Encounter.location.period",
      "path" : "Encounter.location.period",
      "short" : "Periodo de vigencia o atención",
      "definition" : "Periodo de vigencia o atención. Información de encuentro asistencial representada mediante Encounter.location.period.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "constraint" : [{
        "key" : "coo-period",
        "severity" : "error",
        "human" : "El fin del periodo debe ser igual o posterior al inicio cuando ambos tienen precisión comparable.",
        "expression" : "start.empty() or end.empty() or (start <= end)",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"
      }]
    },
    {
      "id" : "Encounter.serviceProvider",
      "path" : "Encounter.serviceProvider",
      "short" : "Prestador responsable",
      "definition" : "Prestador responsable.",
      "comment" : "Consulta:11: Fuente: Obligatorio; tipo: Referencia. Reference Organization IPS responsable; no asegurador.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }],
      "mustSupport" : true
    }]
  }
}

```
