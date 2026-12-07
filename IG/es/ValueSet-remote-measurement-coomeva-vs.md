# Variables de monitoreo remoto - Coomeva - Guía de Implementación Coomeva v0.1.0

## ValueSet: Variables de monitoreo remoto - Coomeva 

 **References** 

* [Monitoreo remoto - Coomeva](StructureDefinition-observation-remote-monitoring-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "remote-measurement-coomeva-vs",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/remote-measurement-coomeva-vs",
  "version" : "0.1.0",
  "name" : "RemoteMeasurementCoomevaVS",
  "title" : "Variables de monitoreo remoto - Coomeva",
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
  "description" : "Selección de conceptos para variables de monitoreo remoto. Conserva los sistemas de origen y no redefine sus códigos.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSelección de conceptos para variables de monitoreo remoto. Conserva los sistemas de origen y no redefine sus códigos.",
  "copyright" : "Selección: Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+. LOINC © Regenstrief Institute; selección ilustrativa extensible según método y espécimen.",
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "concept" : [{
        "code" : "85354-9"
      },
      {
        "code" : "8867-4"
      },
      {
        "code" : "29463-7"
      },
      {
        "code" : "8310-5"
      },
      {
        "code" : "59408-5"
      },
      {
        "code" : "2708-6"
      },
      {
        "code" : "2339-0"
      }]
    }]
  }
}

```
