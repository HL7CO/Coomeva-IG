# CodeSystem: Parentesco del antecedente familiar - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Parentesco del antecedente familiar 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Parentesco del antecedente familiar](ValueSet-ParentescoAntecedenteCodigos.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "ParentescoAntecedente",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/ParentescoAntecedente",
  "version" : "0.1.0",
  "name" : "ParentescoAntecedente",
  "title" : "CodeSystem: Parentesco del antecedente familiar",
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
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "01",
    "display" : "Padres"
  },
  {
    "code" : "02",
    "display" : "Hermanos"
  },
  {
    "code" : "03",
    "display" : "Tíos"
  },
  {
    "code" : "04",
    "display" : "Abuelos"
  }]
}

```
