# Alergia e intolerancia - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Alergia e intolerancia - Coomeva 

**Usages:**

* Examples for this Profile: [AllergyIntolerance/allergy-intolerance-ejemplo-1](AllergyIntolerance-allergy-intolerance-ejemplo-1.md) and [AllergyIntolerance/allergy-intolerance-ejemplo-2](AllergyIntolerance-allergy-intolerance-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-allergy-intolerance-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [AllergyIntolerance](http://hl7.org/fhir/R4/allergyintolerance.html) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [AllergyIntolerance](http://hl7.org/fhir/R4/allergyintolerance.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [AllergyIntolerance](http://hl7.org/fhir/R4/allergyintolerance.html) .

#### Terminology Bindings (Differential)

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [AllergyIntolerance](http://hl7.org/fhir/R4/allergyintolerance.html) .

** Summary **

Mandatory: 4 elements
 Must-Support: 16 elements

**Structures**

This structure refers to these other structures:

* [Paciente - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva)](StructureDefinition-patient-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-allergy-intolerance-coomeva.csv), [Excel](../StructureDefinition-allergy-intolerance-coomeva.xlsx), [Schematron](../StructureDefinition-allergy-intolerance-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "allergy-intolerance-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/allergy-intolerance-coomeva",
  "version" : "0.1.0",
  "name" : "AllergyIntoleranceCoomeva",
  "title" : "Alergia e intolerancia - Coomeva",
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
  "description" : "Riesgo alérgico con sustancia concreta, manifestaciones, gravedad y verificación; ausencia de datos no equivale a ausencia de alergia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nRiesgo alérgico con sustancia concreta, manifestaciones, gravedad y verificación; ausencia de datos no equivale a ausencia de alergia.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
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
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "AllergyIntolerance",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/AllergyIntolerance",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "AllergyIntolerance",
      "path" : "AllergyIntolerance"
    },
    {
      "id" : "AllergyIntolerance.identifier",
      "path" : "AllergyIntolerance.identifier",
      "short" : "Identificadores de negocio",
      "definition" : "Identificadores de negocio. Información de alergia e intolerancia representada mediante AllergyIntolerance.identifier.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.identifier.system",
      "path" : "AllergyIntolerance.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de alergia e intolerancia representada mediante AllergyIntolerance.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.identifier.value",
      "path" : "AllergyIntolerance.identifier.value",
      "short" : "Identificador del registro",
      "definition" : "Identificador del registro.",
      "comment" : "Alergias:1: Fuente: Obligatorio; tipo: Texto. Identificador del registro de riesgo alérgico.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.clinicalStatus",
      "path" : "AllergyIntolerance.clinicalStatus",
      "short" : "Activa, inactiva, resuelta",
      "definition" : "Activa, inactiva, resuelta.",
      "comment" : "Alergias:7: Fuente: Condicional; tipo: Lista. Active/inactive/resolved; atender invariantes y verificationStatus; RDA fija verificación confirmed, no proyectar sospecha como confirmada. Terminología: ALLERGYCLIN.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.verificationStatus",
      "path" : "AllergyIntolerance.verificationStatus",
      "short" : "Estado de verificación",
      "definition" : "Estado de verificación. Información de alergia e intolerancia representada mediante AllergyIntolerance.verificationStatus.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.type",
      "path" : "AllergyIntolerance.type",
      "short" : "Alergia o intolerancia",
      "definition" : "Alergia o intolerancia.",
      "comment" : "Alergias:4: Fuente: Condicional; tipo: Lista. Allergy/intolerance; diferente de categoría alérgeno RDA. Terminología: ALLERGYTYPE.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.category",
      "path" : "AllergyIntolerance.category",
      "short" : "Categoría funcional",
      "definition" : "Categoría funcional. Información de alergia e intolerancia representada mediante AllergyIntolerance.category.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.criticality",
      "path" : "AllergyIntolerance.criticality",
      "short" : "Alergia e intolerancia · criticality",
      "definition" : "Alergia e intolerancia · criticality. Información de alergia e intolerancia representada mediante AllergyIntolerance.criticality.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.code",
      "path" : "AllergyIntolerance.code",
      "short" : "Medicamento, alimento u otra sustancia",
      "definition" : "Medicamento, alimento u otra sustancia.",
      "comment" : "Alergias:3: Fuente: Obligatorio; tipo: Texto/código. RDA code con TipoAlergiaCodigos y texto alérgeno; clasificación nacional no equivale al código específico de sustancia SNOMED/medicamento; usar perfil operacional y proyección si slicing limita coding. Terminología: ALLERGEN, ALLERGYRDA.",
      "min" : 1,
      "mustSupport" : true,
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://hl7.org/fhir/ValueSet/allergyintolerance-code"
      }
    },
    {
      "id" : "AllergyIntolerance.patient",
      "path" : "AllergyIntolerance.patient",
      "short" : "Paciente asociado",
      "definition" : "Paciente asociado.",
      "comment" : "Alergias:2: Fuente: Obligatorio; tipo: Referencia. Paciente al que corresponde riesgo.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.encounter",
      "path" : "AllergyIntolerance.encounter",
      "short" : "Alergia e intolerancia · encounter",
      "definition" : "Alergia e intolerancia · encounter. Información de alergia e intolerancia representada mediante AllergyIntolerance.encounter.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.onset[x]",
      "path" : "AllergyIntolerance.onset[x]",
      "short" : "Alergia e intolerancia · onset[x]",
      "definition" : "Alergia e intolerancia · onset[x]. Información de alergia e intolerancia representada mediante AllergyIntolerance.onset[x].",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.recordedDate",
      "path" : "AllergyIntolerance.recordedDate",
      "short" : "Fecha de documentación",
      "definition" : "Fecha de documentación.",
      "comment" : "Alergias:8: Fuente: Condicional; tipo: Fecha. Fecha documentación; distinta de onset o reaction.onset.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.reaction",
      "path" : "AllergyIntolerance.reaction",
      "short" : "Alergia e intolerancia · reaction",
      "definition" : "Alergia e intolerancia · reaction. Información de alergia e intolerancia representada mediante AllergyIntolerance.reaction.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.reaction.manifestation",
      "path" : "AllergyIntolerance.reaction.manifestation",
      "short" : "Manifestación clínica",
      "definition" : "Manifestación clínica.",
      "comment" : "Alergias:5: Fuente: Condicional; tipo: Texto/código. Por reaction 0..*; manifestaciones clínicas, no el agente causal; código SNOMED CT o texto si no hay código. Terminología: CLINICAL.",
      "mustSupport" : true
    },
    {
      "id" : "AllergyIntolerance.reaction.severity",
      "path" : "AllergyIntolerance.reaction.severity",
      "short" : "Leve, moderada, severa",
      "definition" : "Leve, moderada, severa.",
      "comment" : "Alergias:6: Fuente: Condicional; tipo: Lista. Mild/moderate/severe por reacción; no sustituir criticality (riesgo futuro). Terminología: SEVERITY.",
      "mustSupport" : true
    }]
  }
}

```
