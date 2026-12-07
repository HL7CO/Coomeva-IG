# CodeSystem: Modalidad de realización de la tecnología de salud - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Modalidad de realización de la tecnología de salud 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [CodeSystem: Modalidad de realización de la tecnología de salud](ValueSet-ColombianTechModalityCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianTechModality",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianTechModality",
  "version" : "0.1.0",
  "name" : "ColombianTechModality",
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
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 9,
  "concept" : [{
    "code" : "01",
    "display" : "Intramural"
  },
  {
    "code" : "02",
    "display" : "Extramural unidad móvil"
  },
  {
    "code" : "03",
    "display" : "Extramural domiciliaria"
  },
  {
    "code" : "04",
    "display" : "Extramural jornada de salud"
  },
  {
    "code" : "05",
    "display" : "Extramural (atención pre hospitalaria o transporte asistencial)"
  },
  {
    "code" : "06",
    "display" : "Telemedicina interactiva"
  },
  {
    "code" : "07",
    "display" : "Telemedicina no interactiva"
  },
  {
    "code" : "08",
    "display" : "Telemedicina - Telexperticia"
  },
  {
    "code" : "09",
    "display" : "Telemedicina - Telemonitoreo"
  }]
}

```
