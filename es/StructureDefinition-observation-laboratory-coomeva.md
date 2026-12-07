# Resultado de laboratorio - Coomeva - Guía de Implementación Coomeva v0.1.0

## Perfil de los recursos: Resultado de laboratorio - Coomeva 

**Usages:**

* Examples for this Profile: [Observation/observation-laboratory-ejemplo-1](Observation-observation-laboratory-ejemplo-1.md) and [Observation/observation-laboratory-ejemplo-2](Observation-observation-laboratory-ejemplo-2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/salud.coomeva|current/StructureDefinition/StructureDefinition-observation-laboratory-coomeva.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, definiciones completas (snapshot) y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de definición completa (snapshot)](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

#### Terminology Bindings (Differential)

#### Constraints

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

** Summary **

Mandatory: 7 elements(3 nested mandatory elements)
 Must-Support: 4 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Espécimen - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva)](StructureDefinition-specimen-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

#### Terminology Bindings (Differential)

#### Constraints

 **Vista de definición completa (snapshot)View** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [ObservationCoomeva](StructureDefinition-observation-coomeva.md) .

** Summary **

Mandatory: 7 elements(3 nested mandatory elements)
 Must-Support: 4 elements

**Structures**

This structure refers to these other structures:

* [Orden de servicio - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva)](StructureDefinition-service-request-coomeva.md)
* [Organización prestadora - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva)](StructureDefinition-organization-provider-coomeva.md)
* [Espécimen - Coomeva (https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva)](StructureDefinition-specimen-coomeva.md)

**[Maturity](http://hl7.org/fhir/versions.html#maturity)**: 1

 

Otras representaciones de perfil: [CSV](../StructureDefinition-observation-laboratory-coomeva.csv), [Excel](../StructureDefinition-observation-laboratory-coomeva.xlsx), [Schematron](../StructureDefinition-observation-laboratory-coomeva.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "observation-laboratory-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva",
  "version" : "0.1.0",
  "name" : "ObservationLaboratoryCoomeva",
  "title" : "Resultado de laboratorio - Coomeva",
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
  "description" : "Resultado atómico de laboratorio con código LOINC, valor o ausencia, unidades, rango y ejecutor. No confunde analito con CUPS.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nResultado atómico de laboratorio con código LOINC, valor o ausencia, unidades, rango y ejecutor. No confunde analito con CUPS.\n\nDefine el intercambio operacional de Coomeva Medicina Prepagada conforme a FHIR R4. Los datos condicionales se incluyen cuando existen y aplican; no se completan con valores ficticios. Los ejemplos son sintéticos.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "sct-concept",
    "uri" : "http://snomed.info/conceptdomain",
    "name" : "SNOMED CT Concept Domain Binding"
  },
  {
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
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "sct-attr",
    "uri" : "http://snomed.org/attributebinding",
    "name" : "SNOMED CT Attribute Binding"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Observation",
  "baseDefinition" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Observation",
      "path" : "Observation",
      "constraint" : [{
        "key" : "coo-result",
        "severity" : "error",
        "human" : "Debe existir un resultado, componentes, miembros o una razón de ausencia.",
        "expression" : "value.exists() or component.exists() or hasMember.exists() or dataAbsentReason.exists()",
        "source" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva"
      }]
    },
    {
      "id" : "Observation.identifier",
      "path" : "Observation.identifier",
      "definition" : "Identificadores de negocio. Información de resultado de laboratorio representada mediante Observation.identifier.",
      "min" : 1
    },
    {
      "id" : "Observation.identifier.system",
      "path" : "Observation.identifier.system",
      "short" : "Sistema de identificación o codificación",
      "definition" : "Sistema de identificación o codificación. Información de resultado de laboratorio representada mediante Observation.identifier.system.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.identifier.value",
      "path" : "Observation.identifier.value",
      "short" : "Identificador único del resultado/informe",
      "definition" : "Identificador único del resultado/informe.",
      "comment" : "Laboratorios:2: Fuente: Obligatorio; tipo: Texto. ID de resultado atómico; si el dato identifica informe usar DiagnosticReport.identifier; distinguir IDs.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.basedOn",
      "path" : "Observation.basedOn",
      "short" : "Resultado de laboratorio · basedOn",
      "definition" : "Resultado de laboratorio · basedOn. Información de resultado de laboratorio representada mediante Observation.basedOn.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"]
      }]
    },
    {
      "id" : "Observation.status",
      "path" : "Observation.status",
      "short" : "Preliminar, final, corregido, cancelado",
      "definition" : "Preliminar, final, corregido, cancelado.",
      "comment" : "Laboratorios:20: Fuente: Obligatorio; tipo: Lista. Homologar preliminary/final/corrected/cancelled; estado del informe por separado si existe. ProcedureResultRDA fija status=final, conservar estados restantes en perfil operacional. Terminología: OBSSTATUS."
    },
    {
      "id" : "Observation.category",
      "path" : "Observation.category",
      "definition" : "Categoría funcional. Información de resultado de laboratorio representada mediante Observation.category.",
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "laboratory"
        }]
      }
    },
    {
      "id" : "Observation.code",
      "path" : "Observation.code",
      "short" : "Código estandarizado o local del examen",
      "definition" : "Código estandarizado o local del examen.",
      "comment" : "Laboratorios:10: Fuente: Obligatorio; tipo: Texto. LOINC para analito/medición; RDA ProcedureResultRDA exige CoCUPSProcedures, código CUPS para procedimiento; codificación dual sólo si equivalencia exacta o proyectar al procedimiento relacionado. Terminología: LOINC, CUPS.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/laboratory-test-coomeva-vs"
      }
    },
    {
      "id" : "Observation.code.coding",
      "path" : "Observation.code.coding",
      "short" : "Código propio del laboratorio para homologación",
      "definition" : "Código propio del laboratorio para homologación.",
      "comment" : "Laboratorios:11: Fuente: Condicional; tipo: Texto. Coding local con system propio, sólo coexistir en mismo concepto si equivalencia comprobada; ConceptMap para homologación. Terminología: LABLOCAL.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.code.text",
      "path" : "Observation.code.text",
      "short" : "Nombre legible del examen",
      "definition" : "Nombre legible del examen.",
      "comment" : "Laboratorios:12: Fuente: Obligatorio; tipo: Texto. Nombre legible; display en coding cuando corresponde; no sustituir código obligatorio.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Observation.subject",
      "path" : "Observation.subject",
      "short" : "Identificador del paciente al que pertenece el resultado",
      "definition" : "Identificador del paciente al que pertenece el resultado.",
      "comment" : "Laboratorios:3: Fuente: Obligatorio; tipo: Referencia. Paciente; repetir referencia en ServiceRequest, Specimen, DiagnosticReport según correspondencia; proponer 1..1."
    },
    {
      "id" : "Observation.issued",
      "path" : "Observation.issued",
      "short" : "Momento en que el resultado queda disponible",
      "definition" : "Momento en que el resultado queda disponible.",
      "comment" : "Laboratorios:8: Fuente: Obligatorio; tipo: Fecha-hora. Momento de disponibilidad (instant), no effective clínico; DiagnosticReport.issued si informe.",
      "min" : 1
    },
    {
      "id" : "Observation.performer",
      "path" : "Observation.performer",
      "short" : "Organización/sede que procesó la muestra",
      "definition" : "Organización/sede que procesó la muestra.",
      "comment" : "Laboratorios:21: Fuente: Obligatorio; tipo: Referencia. Reference Organization laboratorio; sede real mediante Encounter.location o referencia adicional de flujo; performer no admite Location en R4.",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"]
      }]
    },
    {
      "id" : "Observation.value[x]",
      "path" : "Observation.value[x]",
      "short" : "Valor reportado por el laboratorio / Numérico, texto, categórico, ordinal",
      "definition" : "Valor reportado por el laboratorio. Numérico, texto, categórico, ordinal.",
      "comment" : "Laboratorios:14: Fuente: Obligatorio; tipo: Texto/Decimal. Choice Quantity, CodeableConcept, string, integer, etc.; resultado ausente usar dataAbsentReason con motivo, no cero ni texto vacío. Terminología: LABVALUE. Laboratorios:15: Fuente: Obligatorio; tipo: Lista. Derivado del tipo real del choice y reglas de ObservationDefinition si se usa; no crear código redundante de tipo salvo necesidad externa."
    },
    {
      "id" : "Observation.value[x]:valueQuantity",
      "path" : "Observation.value[x]",
      "sliceName" : "valueQuantity",
      "type" : [{
        "code" : "Quantity"
      }]
    },
    {
      "id" : "Observation.value[x]:valueQuantity.value",
      "path" : "Observation.value[x].value",
      "short" : "Valor del dato",
      "definition" : "Valor del dato. Información de resultado de laboratorio representada mediante Observation.valueQuantity.value.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "min" : 1
    },
    {
      "id" : "Observation.value[x]:valueQuantity.unit",
      "path" : "Observation.value[x].unit",
      "short" : "Unidad de medida del resultado",
      "definition" : "Unidad de medida del resultado.",
      "comment" : "Laboratorios:16: Fuente: Condicional; tipo: Texto. unit legible; además system=http://unitsofmeasure.org y code UCUM; para no cuantitativo no forzar unidad. Terminología: UCUM."
    },
    {
      "id" : "Observation.value[x]:valueQuantity.system",
      "path" : "Observation.value[x].system",
      "definition" : "Sistema de identificación o codificación. Información de resultado de laboratorio representada mediante Observation.valueQuantity.system.",
      "min" : 1
    },
    {
      "id" : "Observation.value[x]:valueQuantity.code",
      "path" : "Observation.value[x].code",
      "definition" : "Concepto codificado. Información de resultado de laboratorio representada mediante Observation.valueQuantity.code.",
      "min" : 1
    },
    {
      "id" : "Observation.interpretation",
      "path" : "Observation.interpretation",
      "short" : "Normal, alto, bajo, positivo, negativo u otra",
      "definition" : "Normal, alto, bajo, positivo, negativo u otra.",
      "comment" : "Laboratorios:19: Fuente: Condicional; tipo: Lista. Normal/alto/bajo/positivo/negativo; no confundir con resultado categórico. Terminología: INTERPRETATION."
    },
    {
      "id" : "Observation.note.text",
      "path" : "Observation.note.text",
      "short" : "Comentario técnico o clínico asociado al resultado",
      "definition" : "Comentario técnico o clínico asociado al resultado.",
      "comment" : "Laboratorios:23: Fuente: Condicional; tipo: Texto. Por Annotation 0..*; comentarios no reemplazan interpretación codificada; para informe usar DiagnosticReport.conclusion según contenido."
    },
    {
      "id" : "Observation.method",
      "path" : "Observation.method",
      "short" : "Método utilizado cuando sea relevante",
      "definition" : "Método utilizado cuando sea relevante.",
      "comment" : "Laboratorios:22: Fuente: Opcional; tipo: Texto. Método analítico codificado si disponible; no sustituir código LOINC cuando método forma parte de la prueba. Terminología: METHOD."
    },
    {
      "id" : "Observation.specimen",
      "path" : "Observation.specimen",
      "short" : "Resultado de laboratorio · specimen",
      "definition" : "Resultado de laboratorio · specimen. Información de resultado de laboratorio representada mediante Observation.specimen.",
      "comment" : "Se respeta la semántica FHIR R4 del elemento. MustSupport exige capacidad de captura e intercambio cuando el dato existe; no aumenta por sí solo su cardinalidad.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva"]
      }]
    },
    {
      "id" : "Observation.referenceRange.low.value",
      "path" : "Observation.referenceRange.low.value",
      "short" : "Límite inferior del rango de referencia",
      "definition" : "Límite inferior del rango de referencia.",
      "comment" : "Laboratorios:17: Fuente: Condicional; tipo: Decimal. Límite inferior del mismo range; SimpleQuantity con unidad, población/método si aplica."
    },
    {
      "id" : "Observation.referenceRange.high.value",
      "path" : "Observation.referenceRange.high.value",
      "short" : "Límite superior del rango de referencia",
      "definition" : "Límite superior del rango de referencia.",
      "comment" : "Laboratorios:18: Fuente: Condicional; tipo: Decimal. Límite superior; validar low <= high con unidades comparables."
    }]
  }
}

```
