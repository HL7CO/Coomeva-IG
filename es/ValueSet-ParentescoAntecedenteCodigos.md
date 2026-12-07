# ValueSet: Parentesco del antecedente familiar - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Parentesco del antecedente familiar 

 **References** 

* [Antecedente familiar - Coomeva](StructureDefinition-family-member-history-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ParentescoAntecedenteCodigos",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/ParentescoAntecedenteCodigos",
  "version" : "0.1.0",
  "name" : "ParentescoAntecedenteCodigos",
  "title" : "ValueSet: Parentesco del antecedente familiar",
  "status" : "active",
  "experimental" : false,
  "date" : "2022-06-16",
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
  "description" : "Código de clasificación del parentesco del antecedente familiar",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de parentesco del antecedente familiar",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2024+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ParentescoAntecedente"
    }]
  }
}

```
