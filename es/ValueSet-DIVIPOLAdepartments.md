# ValueSet: DIVIPOLA Departments - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: DIVIPOLA Departments 

 **References** 

* [Extension: DivipolaDepartment](StructureDefinition-ExtensionDivipolaDepartment.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "DIVIPOLAdepartments",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/DIVIPOLAdepartments",
  "version" : "0.1.0",
  "name" : "DIVIPOLAdepartments",
  "title" : "ValueSet: DIVIPOLA Departments",
  "status" : "active",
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
  "description" : "Conjunto de valores codificados para los departamentos de Colombia, según la codificación DIVIPOLA.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores del sistema de codificación DIVIPOLA contiene los nomencladores de departamentos (entidades territoriales) dentro de la jurisdicción de Colombia, utilizado en las *Extensiones FHIR* asociadas con el tipo de dato *Address*.",
  "copyright" : "DANE, CC-BY-4.0 1967+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/DIVIPOLA",
      "concept" : [{
        "code" : "05",
        "display" : "ANTIOQUIA"
      },
      {
        "code" : "08",
        "display" : "ATLÁNTICO"
      },
      {
        "code" : "11",
        "display" : "BOGOTÁ, D.C."
      },
      {
        "code" : "13",
        "display" : "BOLÍVAR"
      },
      {
        "code" : "15",
        "display" : "BOYACÁ"
      },
      {
        "code" : "17",
        "display" : "CALDAS"
      },
      {
        "code" : "18",
        "display" : "CAQUETÁ"
      },
      {
        "code" : "19",
        "display" : "CAUCA"
      },
      {
        "code" : "20",
        "display" : "CESAR"
      },
      {
        "code" : "23",
        "display" : "CÓRDOBA"
      },
      {
        "code" : "25",
        "display" : "CUNDINAMARCA"
      },
      {
        "code" : "27",
        "display" : "CHOCÓ"
      },
      {
        "code" : "41",
        "display" : "HUILA"
      },
      {
        "code" : "44",
        "display" : "LA GUAJIRA"
      },
      {
        "code" : "47",
        "display" : "MAGDALENA"
      },
      {
        "code" : "50",
        "display" : "META"
      },
      {
        "code" : "52",
        "display" : "NARIÑO"
      },
      {
        "code" : "54",
        "display" : "NORTE DE SANTANDER"
      },
      {
        "code" : "63",
        "display" : "QUINDÍO"
      },
      {
        "code" : "66",
        "display" : "RISARALDA"
      },
      {
        "code" : "68",
        "display" : "SANTANDER"
      },
      {
        "code" : "70",
        "display" : "SUCRE"
      },
      {
        "code" : "73",
        "display" : "TOLIMA"
      },
      {
        "code" : "76",
        "display" : "VALLE DEL CAUCA"
      },
      {
        "code" : "81",
        "display" : "ARAUCA"
      },
      {
        "code" : "85",
        "display" : "CASANARE"
      },
      {
        "code" : "86",
        "display" : "PUTUMAYO"
      },
      {
        "code" : "88",
        "display" : "ARCHIPIÉLAGO DE SAN ANDRÉS, PROVIDENCIA Y SANTA CATALINA"
      },
      {
        "code" : "91",
        "display" : "AMAZONAS"
      },
      {
        "code" : "94",
        "display" : "GUAINÍA"
      },
      {
        "code" : "95",
        "display" : "GUAVIARE"
      },
      {
        "code" : "97",
        "display" : "VAUPÉS"
      },
      {
        "code" : "99",
        "display" : "VICHADA"
      }]
    }]
  }
}

```
