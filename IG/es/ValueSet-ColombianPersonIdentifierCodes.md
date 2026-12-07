# ValueSet: Colombian Person Identifier Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Colombian Person Identifier Codes 

 **References** 

* [Paciente - Coomeva](StructureDefinition-patient-coomeva.md)
* [Profesional - Coomeva](StructureDefinition-practitioner-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ColombianPersonIdentifierCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ColombianPersonIdentifierCodes",
  "version" : "0.1.0",
  "name" : "ColombianPersonIdentifierCodes",
  "title" : "ValueSet: Colombian Person Identifier Codes",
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
  "description" : "Conjunto de valores codificados de tipos de identificaciones para personas en Colombia",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores de identificadores para personas en Colombia, es utilizado en elementos de recursos FHIR como: *Patient.identifier.type*, *Practitioner.identifier.type*, *Person.identifier.type* y *RelatedPerson.identifier.type*.",
  "copyright" : "HL7 Colombia, CC-BY-4.0, 2024+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ColombianPersonIdentifier",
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
      },
      {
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
        "code" : "DE",
        "display" : "Documento Extranjero"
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
        "code" : "PC",
        "display" : "PEP-TUTOR"
      },
      {
        "code" : "RUT",
        "display" : "Registro Único Tributario"
      },
      {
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
}

```
