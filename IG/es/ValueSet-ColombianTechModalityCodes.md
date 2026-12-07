# CodeSystem: Modalidad de realización de la tecnología de salud - Guía de Implementación Coomeva v0.1.0

## ValueSet: CodeSystem: Modalidad de realización de la tecnología de salud 

 **References** 

* [Encuentro asistencial - Coomeva](StructureDefinition-encounter-coomeva.md)
* [Modalidad tecnológica de oferta - Coomeva](StructureDefinition-service-modality-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianTechModalityCodes",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianTechModalityCodes",
  "version" : "0.1.0",
  "name" : "ColombianTechModalityCodes",
  "title" : "CodeSystem: Modalidad de realización de la tecnología de salud",
  "status" : "active",
  "experimental" : false,
  "date" : "2023-07-30",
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
  "description" : "Sistema de codificación de modalidad de realización de la tecnología de salud.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de la modalidad de realización de la tecnología de salud.]",
  "copyright" : "SISPRO, CCBY4.0 2006+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality"
    }]
  }
}

```
