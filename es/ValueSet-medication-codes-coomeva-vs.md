# Identificación de medicamentos - Coomeva - Guía de Implementación Coomeva v0.1.0

## ValueSet: Identificación de medicamentos - Coomeva 

 **References** 

* [Administración de medicamento - Coomeva](StructureDefinition-medication-administration-coomeva.md)
* [Medicamento - Coomeva](StructureDefinition-medication-coomeva.md)
* [Dispensación - Coomeva](StructureDefinition-medication-dispense-coomeva.md)
* [Prescripción - Coomeva](StructureDefinition-medication-request-coomeva.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "medication-codes-coomeva-vs",
  "language" : "es-CO",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ValueSet/medication-codes-coomeva-vs",
  "version" : "0.1.0",
  "name" : "MedicationCodesCoomevaVS",
  "title" : "Identificación de medicamentos - Coomeva",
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
  "description" : "Selección de conceptos para identificación de medicamentos. Conserva los sistemas de origen y no redefine sus códigos.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "### Propósito\nSelección de conceptos para identificación de medicamentos. Conserva los sistemas de origen y no redefine sus códigos.",
  "copyright" : "Selección: Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+. Terminologías RDA: Ministerio de Salud y Protección Social, CC BY-NC-SA 4.0, 2025+. CUM, IUM completo e IUM primer nivel son granularidades diferentes.",
  "compose" : {
    "include" : [{
      "valueSet" : ["https://fhir.minsalud.gov.co/rda/ValueSet/IUMCodes"]
    },
    {
      "valueSet" : ["https://fhir.minsalud.gov.co/rda/ValueSet/IUMPrimerNivelCodes"]
    },
    {
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUMS"
    }]
  }
}

```
