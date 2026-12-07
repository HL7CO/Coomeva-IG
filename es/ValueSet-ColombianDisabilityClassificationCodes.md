# ValueSet: Colombian Disability ClassificationCodes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Colombian Disability ClassificationCodes 

 **References** 

* [Extension: Disability](StructureDefinition-ExtensionPatientDisability.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianDisabilityClassificationCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianDisabilityClassificationCodes",
  "version" : "0.1.0",
  "name" : "ColombianDisabilityClassificationCodes",
  "title" : "ValueSet: Colombian Disability ClassificationCodes",
  "status" : "active",
  "experimental" : false,
  "date" : "2024-11-19",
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
  "description" : "Conjunto de valores codificados de clasificación general de discapacidad para pacientes en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores de clasificación general de discapacidad de pacientes en Colombia, se utiliza en una *Extensión del recurso FHIR Patient*. Debido a que esta codificación no ofrece la semántica suficiente, se recomienda el uso del recurso *FHIR Condition* para describir el detalle de la condición de discapacidad de un paciente.",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2021+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianDisabilityClassification"
    }]
  }
}

```
