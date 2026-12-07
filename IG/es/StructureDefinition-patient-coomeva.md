# Paciente - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Paciente - Coomeva 

**Usages:**

* Refer to this Profile: [Alergia e intolerancia - Coomeva](StructureDefinition-allergy-intolerance-coomeva.md), [Plan individual de atención - Coomeva](StructureDefinition-care-plan-coomeva.md), [Solicitud de autorización financiera - Coomeva](StructureDefinition-claim-coomeva.md), [Comunicación clínica - Coomeva](StructureDefinition-communication-coomeva.md)... Show 22 more, [Diagnóstico y problema - Coomeva](StructureDefinition-condition-coomeva.md), [Consentimiento - Coomeva](StructureDefinition-consent-coomeva.md), [Cobertura - Coomeva](StructureDefinition-coverage-coomeva.md), [Alerta clínica - Coomeva](StructureDefinition-detected-issue-coomeva.md), [Dispositivo - Coomeva](StructureDefinition-device-coomeva.md), [Informe diagnóstico - Coomeva](StructureDefinition-diagnostic-report-coomeva.md), [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md), [Episodio de seguimiento - Coomeva](StructureDefinition-episode-of-care-coomeva.md), [Antecedente familiar - Coomeva](StructureDefinition-family-member-history-coomeva.md), [Indicador persistente - Coomeva](StructureDefinition-flag-coomeva.md), [Estudio de imágenes - Coomeva](StructureDefinition-imaging-study-coomeva.md), [Inmunización - Coomeva](StructureDefinition-immunization-coomeva.md), [Administración de medicamento - Coomeva](StructureDefinition-medication-administration-coomeva.md), [Dispensación - Coomeva](StructureDefinition-medication-dispense-coomeva.md), [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md), [Observación clínica - Coomeva](StructureDefinition-observation-coomeva.md), [Procedimiento - Coomeva](StructureDefinition-procedure-coomeva.md), [Respuestas de evaluación - Coomeva](StructureDefinition-questionnaire-response-coomeva.md), [Persona relacionada - Coomeva](StructureDefinition-related-person-coomeva.md), [Orden de servicio - Coomeva](StructureDefinition-service-request-coomeva.md), [Espécimen - Coomeva](StructureDefinition-specimen-coomeva.md) and [Revisión clínica de resultado - Coomeva](StructureDefinition-task-result-review-coomeva.md)
* Examples for this Profile: [Patient/patient-ejemplo-1](Patient-patient-ejemplo-1.md) and [Patient/patient-ejemplo-2](Patient-patient-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-patient-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Patient](http://hl7.org/fhir/R4/patient.html) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Patient](http://hl7.org/fhir/R4/patient.html) .

** Summary **

Mandatory: 17 elements
 Must-Support: 32 elements

**Extensions**

This structure refers to these extensions:

* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionBiologicalGender](StructureDefinition-ExtensionBiologicalGender.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientGenderIdentity](StructureDefinition-ExtensionPatientGenderIdentity.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientDisability](StructureDefinition-ExtensionPatientDisability.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientNationality](StructureDefinition-ExtensionPatientNationality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientEthnicity](StructureDefinition-ExtensionPatientEthnicity.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName](StructureDefinition-ExtensionFathersFamilyName.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName](StructureDefinition-ExtensionMothersFamilyName.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contact-channel-coomeva](StructureDefinition-contact-channel-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionResidenceZone](StructureDefinition-ExtensionResidenceZone.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Patient.identifier
* The element 1 is sliced based on the value of Patient.identifier.type.coding
* The element 1 is sliced based on the value of Patient.name
* The element 1 is sliced based on the value of Patient.deceased[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Patient](http://hl7.org/fhir/R4/patient.html) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Patient](http://hl7.org/fhir/R4/patient.html) .

** Summary **

Mandatory: 17 elements
 Must-Support: 32 elements

**Extensions**

This structure refers to these extensions:

* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionBiologicalGender](StructureDefinition-ExtensionBiologicalGender.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientGenderIdentity](StructureDefinition-ExtensionPatientGenderIdentity.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientDisability](StructureDefinition-ExtensionPatientDisability.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientNationality](StructureDefinition-ExtensionPatientNationality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientEthnicity](StructureDefinition-ExtensionPatientEthnicity.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName](StructureDefinition-ExtensionFathersFamilyName.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName](StructureDefinition-ExtensionMothersFamilyName.md)
* [https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contact-channel-coomeva](StructureDefinition-contact-channel-coomeva.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionResidenceZone](StructureDefinition-ExtensionResidenceZone.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaMunicipality](StructureDefinition-ExtensionDivipolaMunicipality.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionDivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)
* [https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionCountryCode](StructureDefinition-ExtensionCountryCode.md)

**Slices**

This structure defines the following [Slices](http://hl7.org/fhir/R4/profiling.html#slices):

* The element 1 is sliced based on the value of Patient.identifier
* The element 1 is sliced based on the value of Patient.identifier.type.coding
* The element 1 is sliced based on the value of Patient.name
* The element 1 is sliced based on the value of Patient.deceased[x]

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-patient-coomeva.csv), [Excel](../StructureDefinition-patient-coomeva.xlsx), [Schematron](../StructureDefinition-patient-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "patient-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva",
  "version" : "0.1.0",
  "name" : "PatientCoomeva",
  "title" : "Paciente - Coomeva",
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
  "description" : "Identidad, demografía y contactos del paciente. Admite identificadores institucionales adicionales y datos nacionales condicionales sin afirmar conformidad documental RDA.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nIdentidad, demografía y contactos del paciente. Admite identificadores institucionales adicionales y datos nacionales condicionales sin afirmar conformidad documental RDA.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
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
  },
  {
    "identity" : "loinc",
    "uri" : "http://loinc.org",
    "name" : "LOINC code for the element"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Patient",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Patient",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Patient",
      "path" : "Patient",
      "constraint" : [{
        "key" : "coo-birth-death",
        "severity" : "error",
        "human" : "La fecha de fallecimiento no puede preceder la fecha de nacimiento.",
        "expression" : "birthDate.empty() or deceased.ofType(dateTime).empty() or (birthDate <= deceased.ofType(dateTime))",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"
      }]
    },
    {
      "id" : "Patient.extension",
      "path" : "Patient.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.extension:biologicalSex",
      "path" : "Patient.extension",
      "sliceName" : "biologicalSex",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionBiologicalGender"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.extension:biologicalSex.value[x]",
      "path" : "Patient.extension.value[x]",
      "short" : "Sexo del maestro",
      "definition" : "Sexo del maestro.",
      "comment" : "Pacientes:10: Fuente: Condicional; tipo: Booleano. RDA slice 1..1. El booleano fuente no permite representar todas las categorías; aclarar sexo biológico vs gender administrativo; Patient.gender usa administrative-gender. Terminología: SEX."
    },
    {
      "id" : "Patient.extension:genderIdentity",
      "path" : "Patient.extension",
      "sliceName" : "genderIdentity",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientGenderIdentity"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.extension:genderIdentity.value[x]",
      "path" : "Patient.extension.value[x]",
      "short" : "Identidad de genero del maestro",
      "definition" : "Identidad de genero del maestro.",
      "comment" : "Pacientes:11: Fuente: Condicional; tipo: Lista desplegable. RDA slice 0..1; no inferir identidad a partir de sexo. Terminología: GENDERID."
    },
    {
      "id" : "Patient.extension:disability",
      "path" : "Patient.extension",
      "sliceName" : "disability",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientDisability"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.extension:disability.value[x]",
      "path" : "Patient.extension.value[x]",
      "short" : "Categoria de discapacidad del maestro / Cuando aplique, discapacidad motora , auditiva,, visual, mental, etc",
      "definition" : "Categoria de discapacidad del maestro. Cuando aplique, discapacidad motora , auditiva,, visual, mental, etc",
      "comment" : "Pacientes:12: Fuente: Condicional; tipo: Lista desplegable. RDA slice 1..*; distinguir ninguna, desconocida y categoría real según catálogo. Terminología: DISABILITY. Pacientes:32: Fuente: Condicional; tipo: Lista múltiple. Consolidar con ítem 12 en lista, no duplicar; detalle funcional adicional en Observation/Condition si necesario. Terminología: DISABILITY."
    },
    {
      "id" : "Patient.extension:nationality",
      "path" : "Patient.extension",
      "sliceName" : "nationality",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientNationality"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.extension:nationality.value[x]",
      "path" : "Patient.extension.value[x]",
      "short" : "Nacionalidad del maestro",
      "definition" : "Nacionalidad del maestro.",
      "comment" : "Pacientes:16: Fuente: Condicional; tipo: Lista desplegable. RDA slice 1..*; nacionalidad no equivale a residencia. Terminología: COUNTRY."
    },
    {
      "id" : "Patient.extension:ethnicity",
      "path" : "Patient.extension",
      "sliceName" : "ethnicity",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionPatientEthnicity"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.extension:ethnicity.value[x]",
      "path" : "Patient.extension.value[x]",
      "short" : "Variable poblacional según catálogo vigente, cuando aplique",
      "definition" : "Variable poblacional según catálogo vigente, cuando aplique.",
      "comment" : "Pacientes:33: Fuente: Condicional; tipo: Lista. RDA slice 1..1; pertenencia poblacional no necesariamente etnia; separar población si catálogo distinto y usar comunidad textual RDA cuando aplique. Terminología: ETHNIC."
    },
    {
      "id" : "Patient.identifier",
      "path" : "Patient.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "pattern",
          "path" : "$this"
        }],
        "rules" : "open"
      },
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de paciente representada mediante Patient.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 2,
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier.type.coding",
      "path" : "Patient.identifier.type.coding",
      "short" : "Tipo de identificación conforme al catálogo institucional/nacional",
      "definition" : "Tipo de identificación conforme al catálogo institucional/nacional.",
      "comment" : "Pacientes:5: Fuente: Obligatorio; tipo: Lista desplegable. RDA coding colombiano 1..1 dentro del identificador nacional; conservar también coding internacional PN. Terminología: DOC."
    },
    {
      "id" : "Patient.identifier.system",
      "path" : "Patient.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de paciente representada mediante Patient.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier.value",
      "path" : "Patient.identifier.value",
      "short" : "Identificador documental. Debe manejarse como texto para conservar ceros y caracteres / Identificador técnico persistente del paciente en el ecosistema CEM/Coomeva/CP, ETC",
      "definition" : "Identificador documental. Debe manejarse como texto para conservar ceros y caracteres. Identificador técnico persistente del paciente en el ecosistema CEM/Coomeva/CP, ETC",
      "comment" : "Pacientes:6: Fuente: Obligatorio; tipo: Número. RDA 1..1 si existe slice; usar string y el namespace de identificación nacional; no confundir con id REST. Pacientes:25: Fuente: Obligatorio; tipo: Texto. Nota matriz: No reemplaza el documento; sirve para deduplicación.. Identificador persistente Coomeva con system propio; PatientRDA tiene slicing cerrado de identifier: usar maestro armonizado o resolver equivalencia, no añadir slice a padre cerrado.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier:national",
      "path" : "Patient.identifier",
      "sliceName" : "national",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier:national.type",
      "path" : "Patient.identifier.type",
      "short" : "Clasificación del elemento",
      "definition" : "Clasificación del elemento. Información de paciente representada mediante Patient.identifier[national].type.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier:national.type.coding",
      "path" : "Patient.identifier.type.coding",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "rules" : "open"
      },
      "short" : "Codificaciones equivalentes del concepto",
      "definition" : "Codificaciones equivalentes del concepto. Información de paciente representada mediante Patient.identifier[national].type.coding.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Patient.identifier:national.type.coding:colombian",
      "path" : "Patient.identifier.type.coding",
      "sliceName" : "colombian",
      "short" : "Paciente · identifier[national].type.coding[colombian]",
      "definition" : "Paciente · identifier[national].type.coding[colombian]. Información de paciente representada mediante Patient.identifier[national].type.coding[colombian].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianPersonIdentifierCodes"
      }
    },
    {
      "id" : "Patient.identifier:national.type.coding:colombian.system",
      "path" : "Patient.identifier.type.coding.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de paciente representada mediante Patient.identifier[national].type.coding[colombian].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "patternUri" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianPersonIdentifier"
    },
    {
      "id" : "Patient.identifier:national.type.coding:colombian.code",
      "path" : "Patient.identifier.type.coding.code",
      "short" : "Concepto codificado",
      "definition" : "Concepto codificado. Información de paciente representada mediante Patient.identifier[national].type.coding[colombian].code.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier:institutional",
      "path" : "Patient.identifier",
      "sliceName" : "institutional",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Patient.identifier:institutional.system",
      "path" : "Patient.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de paciente representada mediante Patient.identifier[institutional].system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "patternUri" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/patient"
    },
    {
      "id" : "Patient.active",
      "path" : "Patient.active",
      "short" : "Vigencia administrativa del registro",
      "definition" : "Vigencia administrativa del registro. Información de paciente representada mediante Patient.active.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.name",
      "path" : "Patient.name",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "use"
        }],
        "rules" : "open"
      },
      "short" : "Nombre registrado",
      "definition" : "Nombre registrado. Información de paciente representada mediante Patient.name.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.name:official",
      "path" : "Patient.name",
      "sliceName" : "official",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Patient.name:official.use",
      "path" : "Patient.name.use",
      "short" : "Uso del dato en su contexto",
      "definition" : "Uso del dato en su contexto. Información de paciente representada mediante Patient.name[official].use.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "patternCode" : "official"
    },
    {
      "id" : "Patient.name:official.family",
      "path" : "Patient.name.family",
      "short" : "Apellidos completos",
      "definition" : "Apellidos completos. Información de paciente representada mediante Patient.name[official].family.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.name:official.family.extension",
      "path" : "Patient.name.family.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.name[official].family.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Patient.name:official.family.extension:firstFamily",
      "path" : "Patient.name.family.extension",
      "sliceName" : "firstFamily",
      "min" : 1,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionFathersFamilyName"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.name:official.family.extension:firstFamily.value[x]",
      "path" : "Patient.name.family.extension.value[x]",
      "short" : "Primer apellido registrado",
      "definition" : "Primer apellido registrado.",
      "comment" : "Pacientes:3: Fuente: Obligatorio; tipo: Texto. RDA slice 0..1; componer family completo con ambos apellidos sin duplicar ni invertir el orden."
    },
    {
      "id" : "Patient.name:official.family.extension:secondFamily",
      "path" : "Patient.name.family.extension",
      "sliceName" : "secondFamily",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionMothersFamilyName"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.name:official.family.extension:secondFamily.value[x]",
      "path" : "Patient.name.family.extension.value[x]",
      "short" : "Segundo apellido, cuando aplique",
      "definition" : "Segundo apellido, cuando aplique.",
      "comment" : "Pacientes:4: Fuente: Condicional; tipo: Texto. RDA slice 0..1; omitir si no aplica."
    },
    {
      "id" : "Patient.name:official.given",
      "path" : "Patient.name.given",
      "short" : "Primer nombre registrado del individuo / Segundo nombre, cuando aplique",
      "definition" : "Primer nombre registrado del individuo. Segundo nombre, cuando aplique.",
      "comment" : "Pacientes:1: Fuente: Obligatorio; tipo: Texto. Primer componente de given; RDA nombre oficial y given 1..2; exigir primer nombre en Coomeva. Pacientes:2: Fuente: Condicional; tipo: Texto. Segundo componente si existe; no crear nombre vacío.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.telecom",
      "path" : "Patient.telecom",
      "short" : "Paciente · telecom",
      "definition" : "Paciente · telecom. Información de paciente representada mediante Patient.telecom.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.telecom.extension",
      "path" : "Patient.telecom.extension",
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.telecom.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.telecom.extension:channel",
      "path" : "Patient.telecom.extension",
      "sliceName" : "channel",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contact-channel-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.telecom.system",
      "path" : "Patient.telecom.system",
      "short" : "Canal autorizado/preferido para contacto: llamada, SMS, correo, WhatsApp, app",
      "definition" : "Canal autorizado/preferido para contacto: llamada, SMS, correo, WhatsApp, app.",
      "comment" : "Pacientes:29: Fuente: Condicional; tipo: Lista. Preferencia mediante rank y system; WhatsApp/app no equivalen a phone/email automáticamente; extensión candidata si canal no representable; autorización separada (Consent). Terminología: CONTACTSYSTEM, CHANNEL."
    },
    {
      "id" : "Patient.telecom.value",
      "path" : "Patient.telecom.value",
      "short" : "Número de contacto. Debe manejarse como texto / Correo electronico del maestro / Contacto telefónico secundario",
      "definition" : "Número de contacto. Debe manejarse como texto. Correo electronico del maestro. Contacto telefónico secundario.",
      "comment" : "Pacientes:22: Fuente: Condicional; tipo: Número. Nota matriz: Verificar conforme a la parametrziación del sistema si se debe conservar como tipo de campo texto o numero. String; rank=1 si preferido; normalizar sin perder extensiones. Pacientes:23: Fuente: Condicional; tipo: Texto. Validar sintaxis; distinguir correo de contacto de identificador. Pacientes:28: Fuente: Opcional; tipo: Texto. Segundo ContactPoint, rank distinto; no concatenar."
    },
    {
      "id" : "Patient.gender",
      "path" : "Patient.gender",
      "short" : "Paciente · gender",
      "definition" : "Paciente · gender. Información de paciente representada mediante Patient.gender.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.birthDate",
      "path" : "Patient.birthDate",
      "short" : "Fecha de nacimiento usada para identificación y cálculo dinámico de edad / No se recomienda intercambiar como dato maestro; derivar edad desde fecha de nacimiento y fecha de corte",
      "definition" : "Fecha de nacimiento usada para identificación y cálculo dinámico de edad. No se recomienda intercambiar como dato maestro; derivar edad desde fecha de nacimiento y fecha de corte.",
      "comment" : "Pacientes:7: Fuente: Obligatorio; tipo: Fecha. RDA 1..1; fecha de nacimiento, no fecha de captura. Pacientes:8: Fuente: No solicitar / Derivar; tipo: Número. Nota matriz: Derivar dinámicamente desde fecha de nacimiento; evitar almacenar un valor que envejece.. Derivado: edad al corte, años cumplidos; FHIRPath selecciona la fecha base, no almacena edad. Calcular con calendario y fecha de referencia.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Patient.deceased[x]",
      "path" : "Patient.deceased[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Paciente · deceased[x]",
      "definition" : "Paciente · deceased[x]. Información de paciente representada mediante Patient.deceased[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.deceased[x]:deceasedBoolean",
      "path" : "Patient.deceased[x]",
      "sliceName" : "deceasedBoolean",
      "short" : "Indica si el paciente está vivo, fallecido u otro estado definido",
      "definition" : "Indica si el paciente está vivo, fallecido u otro estado definido.",
      "comment" : "Pacientes:26: Fuente: Obligatorio; tipo: Lista. Vivo=false, fallecido=true o fecha; desconocido sin afirmar false; otros estados necesitan definición; no confundir con active.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "boolean"
      }]
    },
    {
      "id" : "Patient.deceased[x]:deceasedDateTime",
      "path" : "Patient.deceased[x]",
      "sliceName" : "deceasedDateTime",
      "short" : "Fecha/hora de fallecimiento cuando aplique",
      "definition" : "Fecha/hora de fallecimiento cuando aplique.",
      "comment" : "Pacientes:27: Fuente: Condicional; tipo: Fecha-hora. Si fecha conocida usar dateTime en lugar de boolean; choice mutuamente excluyente; preservar precisión.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "dateTime"
      }]
    },
    {
      "id" : "Patient.address",
      "path" : "Patient.address",
      "short" : "Paciente · address",
      "definition" : "Paciente · address. Información de paciente representada mediante Patient.address.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.address.extension",
      "path" : "Patient.address.extension",
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.address.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.address.extension:zone",
      "path" : "Patient.address.extension",
      "sliceName" : "zone",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://fhir.minsalud.gov.co/rda/StructureDefinition/ExtensionResidenceZone"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Patient.address.extension:zone.value[x]",
      "path" : "Patient.address.extension.value[x]",
      "short" : "Zona del maestro",
      "definition" : "Zona del maestro.",
      "comment" : "Pacientes:20: Fuente: Condicional; tipo: Lista desplegable. RDA slice 1..1 en dirección; no inferir del código municipal. Terminología: ZONE."
    },
    {
      "id" : "Patient.address.line",
      "path" : "Patient.address.line",
      "short" : "Dirección del maestro",
      "definition" : "Dirección del maestro.",
      "comment" : "Pacientes:21: Fuente: Condicional; tipo: Texto. Dirección de residencia; si texto no estructurado conservar también address.text; proteger dato sensible."
    },
    {
      "id" : "Patient.address.city.extension",
      "path" : "Patient.address.city.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.address.city.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.address.city.extension:municipality",
      "path" : "Patient.address.city.extension",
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
      "id" : "Patient.address.city.extension:municipality.value[x]",
      "path" : "Patient.address.city.extension.value[x]",
      "short" : "Ciudad de residencia del maestro",
      "definition" : "Ciudad de residencia del maestro.",
      "comment" : "Pacientes:19: Fuente: Condicional; tipo: Lista desplegable. RDA slice 0..1; city string 1..1 en dirección física RDA. Terminología: MUNI."
    },
    {
      "id" : "Patient.address.state.extension",
      "path" : "Patient.address.state.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.address.state.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.address.state.extension:department",
      "path" : "Patient.address.state.extension",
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
      "id" : "Patient.address.state.extension:department.value[x]",
      "path" : "Patient.address.state.extension.value[x]",
      "short" : "Departamento de residencia del maestro",
      "definition" : "Departamento de residencia del maestro.",
      "comment" : "Pacientes:18: Fuente: Condicional; tipo: Lista desplegable. Conservar address.state string; verificar si slice está admitido en PatientRDA, usar Core CO/compatibilidad si no; DIVIPOLA sólo Colombia. PatientRDA consultado requiere dirección HomeAddress; si state queda fuera del perfil publicado, proyectar sólo lo permitido. Terminología: DEPT."
    },
    {
      "id" : "Patient.address.country.extension",
      "path" : "Patient.address.country.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Información complementaria definida por extensión",
      "definition" : "Información complementaria definida por extensión. Información de paciente representada mediante Patient.address.country.extension.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad."
    },
    {
      "id" : "Patient.address.country.extension:countryCode",
      "path" : "Patient.address.country.extension",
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
      "id" : "Patient.address.country.extension:countryCode.value[x]",
      "path" : "Patient.address.country.extension.value[x]",
      "short" : "Pais de residencia del maestro",
      "definition" : "Pais de residencia del maestro.",
      "comment" : "Pacientes:17: Fuente: Condicional; tipo: Lista desplegable. RDA código país 1..1 dentro de country; conservar Patient.address.country (string) y seleccionar domicilio habitual. Terminología: COUNTRY."
    },
    {
      "id" : "Patient.maritalStatus",
      "path" : "Patient.maritalStatus",
      "short" : "Estado civil del maestro",
      "definition" : "Estado civil del maestro.",
      "comment" : "Pacientes:9: Fuente: Condicional; tipo: Lista desplegable. Dato maestro adicional; homologar estados civiles. Terminología: MARITAL.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.contact",
      "path" : "Patient.contact",
      "short" : "Paciente · contact",
      "definition" : "Paciente · contact. Información de paciente representada mediante Patient.contact.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "Patient.contact.name.text",
      "path" : "Patient.contact.name.text",
      "short" : "Persona responsable o cuidador principal cuando aplique",
      "definition" : "Persona responsable o cuidador principal cuando aplique.",
      "comment" : "Pacientes:30: Fuente: Condicional; tipo: Texto. Cuidador en contact si dato breve; RelatedPerson si identidad propia; contact.relationship por aclarar."
    },
    {
      "id" : "Patient.contact.telecom.value",
      "path" : "Patient.contact.telecom.value",
      "short" : "Teléfono/correo del cuidador autorizado",
      "definition" : "Teléfono/correo del cuidador autorizado.",
      "comment" : "Pacientes:31: Fuente: Condicional; tipo: Texto. Un ContactPoint por teléfono/correo, mismo contact; si RelatedPerson usar su telecom; no asumir consentimiento."
    }]
  }
}

```
