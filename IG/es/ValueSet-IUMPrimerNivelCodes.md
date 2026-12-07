# ValueSet: IUM Primer Nivel Codes - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: IUM Primer Nivel Codes 

 **References** 

* Included into [Identificación de medicamentos - Coomeva](ValueSet-medication-codes-coomeva-vs.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "IUMPrimerNivelCodes",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/IUMPrimerNivelCodes",
  "version" : "0.1.0",
  "name" : "IUMPrimerNivelCodes",
  "title" : "ValueSet: IUM Primer Nivel Codes",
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
  "description" : "Conjunto de valores codificados de medicamentos IUM Primer Nivel",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados se utiliza como nomenclador de códigos de medicamentos.",
  "copyright" : "SISPRO, CCBY4.0 2006+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/IUMPrimerNivel"
    }]
  }
}

```
