# CodeSystem: Colombian Person Identifiers - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Colombian Person Identifiers 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Colombian Person Identifier Codes](ValueSet-ColombianPersonIdentifierCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ColombianPersonIdentifier",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianPersonIdentifier",
  "version" : "0.1.0",
  "name" : "ColombianPersonIdentifier",
  "title" : "CodeSystem: Colombian Person Identifiers",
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
  "description" : "Codificación de tipos de identificaciones para personas en Colombia",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de tipos de identificadores para personas en Colombia, utilizado en elementos de recursos FHIR como: *Patient.identifier.type*, *Practitioner.identifier.type*, *Person.identifier.type* y *RelatedPerson.identifier.type*.",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 21,
  "concept" : [{
    "code" : "RNEC",
    "display" : "Registraduría Nacional del Estado Civil",
    "concept" : [{
      "code" : "CN",
      "display" : "Certificado de nacido vivo"
    },
    {
      "code" : "RC",
      "display" : "Registro civil"
    },
    {
      "code" : "TI",
      "display" : "Tarjeta de Identidad"
    },
    {
      "code" : "CC",
      "display" : "Cédula ciudadanía"
    }]
  },
  {
    "code" : "CANCILLERIA",
    "display" : "Cancillería",
    "concept" : [{
      "code" : "PA",
      "display" : "Pasaporte"
    },
    {
      "code" : "CD",
      "display" : "Carné diplomático"
    },
    {
      "code" : "CE",
      "display" : "Cédula de extranjería"
    },
    {
      "code" : "SC",
      "display" : "Salvoconducto de permanencia"
    },
    {
      "code" : "PE",
      "display" : "Permiso Especial de Permanencia"
    },
    {
      "code" : "PT",
      "display" : "Permiso Temporal de Permanencia"
    },
    {
      "code" : "PPT",
      "display" : "Permiso por protección temporal"
    },
    {
      "code" : "DE",
      "display" : "Documento Extranjero"
    },
    {
      "code" : "PC",
      "display" : "PEP-TUTOR"
    }]
  },
  {
    "code" : "DIAN",
    "display" : "Dirección de Impuestos y Aduanas Nacionales",
    "concept" : [{
      "code" : "RUT",
      "display" : "Registro Único Tributario"
    }]
  },
  {
    "code" : "OTROS",
    "display" : "Otras identificaciones",
    "concept" : [{
      "code" : "AS",
      "display" : "Adulto sin identificar"
    },
    {
      "code" : "MS",
      "display" : "Menor sin identificar"
    },
    {
      "code" : "SI",
      "display" : "Sin identificación"
    }]
  }]
}

```
