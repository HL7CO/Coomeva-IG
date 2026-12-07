# Canal preferido de contacto - Coomeva - Guía de Implementación Coomeva v0.1.0

## CodeSystem: Canal preferido de contacto - Coomeva 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Canal preferido de contacto - Coomeva](ValueSet-contact-channel-coomeva.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "contact-channel-coomeva",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/CodeSystem/contact-channel-coomeva",
  "version" : "0.1.0",
  "name" : "ContactChannelCoomevaCS",
  "title" : "Canal preferido de contacto - Coomeva",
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
  "description" : "Catálogo propuesto para canal preferido de contacto. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nCatálogo propuesto para canal preferido de contacto. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "llamada",
    "display" : "Llamada",
    "definition" : "Conversación telefónica por voz."
  },
  {
    "code" : "sms",
    "display" : "SMS",
    "definition" : "Mensaje de texto a número telefónico."
  },
  {
    "code" : "correo",
    "display" : "Correo electrónico",
    "definition" : "Mensaje a dirección de correo electrónico."
  },
  {
    "code" : "whatsapp",
    "display" : "WhatsApp",
    "definition" : "Mensajería mediante WhatsApp; no equivale a autorización de tratamiento de datos."
  },
  {
    "code" : "app",
    "display" : "Aplicación",
    "definition" : "Canal de una aplicación identificada por la institución."
  }]
}

```
