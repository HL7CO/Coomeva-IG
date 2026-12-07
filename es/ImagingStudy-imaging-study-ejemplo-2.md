# Estudio de imágenes — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo ImagingStudy: Estudio de imágenes — escenario 2



## Resource Content

```json
{
  "resourceType" : "ImagingStudy",
  "id" : "imaging-study-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/study",
    "value" : "SYN-002"
  },
  {
    "system" : "urn:dicom:uid",
    "value" : "urn:oid:2.25.2026120102"
  }],
  "status" : "available",
  "subject" : {
    "reference" : "Patient/patient-ejemplo-2"
  },
  "started" : "2026-12-01T09:00:00-05:00",
  "procedureCode" : [{
    "coding" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUPS",
      "code" : "871121"
    }]
  }],
  "location" : {
    "reference" : "Location/location-ejemplo-2"
  },
  "series" : [{
    "uid" : "2.25.20261201021",
    "modality" : {
      "system" : "http://dicom.nema.org/resources/ontology/DCM",
      "code" : "DX"
    }
  }]
}

```
