# CodeSystem: Colombian Healthcare Level - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Healthcare Level 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Healthcare Level](ValueSet-ColombianHealthcareLevelCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianHealthcareLevel",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianHealthcareLevel",
  "version" : "0.1.0",
  "name" : "ColombianHealthcareLevel",
  "title" : "CodeSystem: Colombian Healthcare Level",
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
  "description" : "Sistema de codificación de nivel de complejidad de prestación de servicios de salud en Colombia.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador del nivel de compejidad de atención de las instituciones prestadoras de salud en Colombia (I, II, III, IV), según la información registrada en el REPS.",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "1",
    "display" : "Nivel I"
  },
  {
    "code" : "2",
    "display" : "Nivel II"
  },
  {
    "code" : "3",
    "display" : "Nivel III"
  },
  {
    "code" : "4",
    "display" : "Nivel IV"
  }]
}

```
