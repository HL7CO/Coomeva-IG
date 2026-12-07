# Resource Guía de Implementación Coomeva



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "salud.coomeva",
  "language" : "es",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  }],
  "url" : "https://salud.coomeva.com.co/interoperabilidad/IG/ImplementationGuide/salud.coomeva",
  "version" : "0.1.0",
  "name" : "Coomeva",
  "title" : "Guía de Implementación Coomeva",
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
  "description" : "Guía de Implementación de Coomeva Medicina Prepagada",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "copyright" : "Coomeva Medicina Prepagada, CC BY-NC-SA 4.0, 2026+",
  "packageId" : "salud.coomeva",
  "license" : "CC-BY-NC-SA-4.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7_terminology_r4",
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7_fhir_uv_extensions_r4",
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.1"
  },
  {
    "id" : "hl7_fhir_uv_tools_r4",
    "uri" : "http://hl7.org/fhir/tools/ImplementationGuide/hl7.fhir.uv.tools",
    "packageId" : "hl7.fhir.uv.tools.r4",
    "version" : "1.3.1"
  }],
  "definition" : {
    "extension" : [{
      "extension" : [{
        "url" : "code",
        "valueString" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2026+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "ci-build"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "es"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "excludettl"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "excludexml"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "input/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "template/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://salud.coomeva.com.co/interoperabilidad/IG/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "wantGen-ttl"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "wantGen-ttl-html"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "wantGen-xml"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueString" : "wantGen-xml-html"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2026+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "ci-build"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "es"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludettl"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludexml"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "input/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "template/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://salud.coomeva.com.co/interoperabilidad/IG/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "wantGen-ttl"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "wantGen-ttl-html"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "wantGen-xml"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "wantGen-xml-html"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-medication-administration-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/medication-administration-coomeva"
      },
      "name" : "Administración de medicamento - Coomeva",
      "description" : "Evento efectivo de administración distinto de prescripción y dispensación.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationAdministration"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationAdministration-medication-administration-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "MedicationAdministration/medication-administration-ejemplo-1"
      },
      "name" : "Administración de medicamento — escenario 1",
      "description" : "Ejemplo completamente sintético de administración de medicamento — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-administration-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationAdministration"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationAdministration-medication-administration-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "MedicationAdministration/medication-administration-ejemplo-2"
      },
      "name" : "Administración de medicamento — escenario 2",
      "description" : "Ejemplo completamente sintético de administración de medicamento — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-administration-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-organization-affiliation-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/organization-affiliation-coomeva"
      },
      "name" : "Afiliación de red - Coomeva",
      "description" : "Relación administrativa entre organizaciones, red y vigencia contractual.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "OrganizationAffiliation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "OrganizationAffiliation-organization-affiliation-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "OrganizationAffiliation/organization-affiliation-ejemplo-1"
      },
      "name" : "Afiliación de red — escenario 1",
      "description" : "Ejemplo completamente sintético de afiliación de red — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-affiliation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "OrganizationAffiliation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "OrganizationAffiliation-organization-affiliation-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "OrganizationAffiliation/organization-affiliation-ejemplo-2"
      },
      "name" : "Afiliación de red — escenario 2",
      "description" : "Ejemplo completamente sintético de afiliación de red — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-affiliation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-allergy-intolerance-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/allergy-intolerance-coomeva"
      },
      "name" : "Alergia e intolerancia - Coomeva",
      "description" : "Riesgo alérgico con sustancia concreta, manifestaciones, gravedad y verificación; ausencia de datos no equivale a ausencia de alergia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "AllergyIntolerance"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "AllergyIntolerance-allergy-intolerance-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "AllergyIntolerance/allergy-intolerance-ejemplo-1"
      },
      "name" : "Alergia e intolerancia — escenario 1",
      "description" : "Ejemplo completamente sintético de alergia e intolerancia — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/allergy-intolerance-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "AllergyIntolerance"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "AllergyIntolerance-allergy-intolerance-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "AllergyIntolerance/allergy-intolerance-ejemplo-2"
      },
      "name" : "Alergia e intolerancia — escenario 2",
      "description" : "Ejemplo completamente sintético de alergia e intolerancia — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/allergy-intolerance-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-detected-issue-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/detected-issue-coomeva"
      },
      "name" : "Alerta clínica - Coomeva",
      "description" : "Evento de riesgo o alerta clínica identificado con paciente y evidencia. No se genera únicamente a partir de interpretación anormal.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DetectedIssue"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DetectedIssue-detected-issue-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "DetectedIssue/detected-issue-ejemplo-1"
      },
      "name" : "Alerta clínica — escenario 1",
      "description" : "Ejemplo completamente sintético de alerta clínica — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/detected-issue-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DetectedIssue"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DetectedIssue-detected-issue-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "DetectedIssue/detected-issue-ejemplo-2"
      },
      "name" : "Alerta clínica — escenario 2",
      "description" : "Ejemplo completamente sintético de alerta clínica — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/detected-issue-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-family-member-history-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/family-member-history-coomeva"
      },
      "name" : "Antecedente familiar - Coomeva",
      "description" : "Historia de un familiar relacionada con el paciente, parentesco y condiciones, sin atribuir la enfermedad al paciente.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "FamilyMemberHistory"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "FamilyMemberHistory-family-member-history-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "FamilyMemberHistory/family-member-history-ejemplo-1"
      },
      "name" : "Antecedente familiar — escenario 1",
      "description" : "Ejemplo completamente sintético de antecedente familiar — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/family-member-history-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "FamilyMemberHistory"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "FamilyMemberHistory-family-member-history-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "FamilyMemberHistory/family-member-history-ejemplo-2"
      },
      "name" : "Antecedente familiar — escenario 2",
      "description" : "Ejemplo completamente sintético de antecedente familiar — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/family-member-history-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-condition-history-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/condition-history-coomeva"
      },
      "name" : "Antecedente patológico - Coomeva",
      "description" : "Antecedente patológico personal. Antecedentes familiares, intervenciones y hábitos se registran en sus recursos específicos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-condition-history-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Condition/condition-history-ejemplo-1"
      },
      "name" : "Antecedente patológico — confirmado",
      "description" : "Ejemplo completamente sintético de antecedente patológico — confirmado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-history-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-condition-history-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Condition/condition-history-ejemplo-2"
      },
      "name" : "Antecedente patológico — provisional",
      "description" : "Ejemplo completamente sintético de antecedente patológico — provisional. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-history-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-measurement-quality-coomeva.html"
      }],
      "reference" : {
        "reference" : "ValueSet/measurement-quality-coomeva"
      },
      "name" : "Calidad técnica de la medición - Coomeva",
      "description" : "Catálogo propuesto para calidad técnica de la medición. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-measurement-quality-coomeva.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/measurement-quality-coomeva"
      },
      "name" : "Calidad técnica de la medición - Coomeva",
      "description" : "Catálogo propuesto para calidad técnica de la medición. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-measurement-quality-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/measurement-quality-coomeva"
      },
      "name" : "Calidad técnica del resultado - Coomeva",
      "description" : "Calidad técnica del resultado. Calidad evaluada por el sistema de origen, independiente del estado y la interpretación clínica. El motivo se conserva en text y la autoría en Provenance.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-contact-channel-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/contact-channel-coomeva"
      },
      "name" : "Canal de contacto preferido - Coomeva",
      "description" : "Canal de contacto preferido. Complementa ContactPoint.system y rank; no expresa consentimiento ni autoriza el uso del canal.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-contact-channel-coomeva.html"
      }],
      "reference" : {
        "reference" : "ValueSet/contact-channel-coomeva"
      },
      "name" : "Canal preferido de contacto - Coomeva",
      "description" : "Catálogo propuesto para canal preferido de contacto. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-contact-channel-coomeva.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/contact-channel-coomeva"
      },
      "name" : "Canal preferido de contacto - Coomeva",
      "description" : "Catálogo propuesto para canal preferido de contacto. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-appointment-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/appointment-coomeva"
      },
      "name" : "Cita programada - Coomeva",
      "description" : "Agenda de atención con participantes; las horas previstas no sustituyen el inicio real del encuentro.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Appointment"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Appointment-appointment-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Appointment/appointment-ejemplo-1"
      },
      "name" : "Cita programada — escenario 1",
      "description" : "Ejemplo completamente sintético de cita programada — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/appointment-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Appointment"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Appointment-appointment-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Appointment/appointment-ejemplo-2"
      },
      "name" : "Cita programada — escenario 2",
      "description" : "Ejemplo completamente sintético de cita programada — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/appointment-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-triage-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-triage-coomeva"
      },
      "name" : "Clasificación de triage - Coomeva",
      "description" : "Clasificación de urgencias con el código de observación y las clases nacionales de RDA; preserva estado operacional.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-triage-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-triage-ejemplo-1"
      },
      "name" : "Clasificación de triage — escenario 1",
      "description" : "Ejemplo completamente sintético de clasificación de triage — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-triage-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-triage-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-triage-ejemplo-2"
      },
      "name" : "Clasificación de triage — escenario 2",
      "description" : "Ejemplo completamente sintético de clasificación de triage — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-triage-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-coverage-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/coverage-coomeva"
      },
      "name" : "Cobertura - Coomeva",
      "description" : "Relación de aseguramiento voluntario, beneficiario y pagador; distingue producto de relación con el suscriptor.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Coverage"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Coverage-coverage-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Coverage/coverage-ejemplo-1"
      },
      "name" : "Cobertura — escenario 1",
      "description" : "Ejemplo completamente sintético de cobertura — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Coverage"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Coverage-coverage-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Coverage/coverage-ejemplo-2"
      },
      "name" : "Cobertura — escenario 2",
      "description" : "Ejemplo completamente sintético de cobertura — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/coverage-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-CIUO88AC.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/CIUO88AC"
      },
      "name" : "CodeSystem: CIUO-88 A.C.",
      "description" : "Clasificación Internacional Uniforme de Ocupaciones Adaptada para Colombia (CIUO-88 A.C.).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ClaseTriage.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ClaseTriage"
      },
      "name" : "CodeSystem: Clasificación de Triage.",
      "description" : "Código de clasificación del Triage para un encuentro de urgencias en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-IUMPrimerNivel.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/IUMPrimerNivel"
      },
      "name" : "CodeSystem: Codificación de medicamentos MIPRES",
      "description" : "Sistema de codificación de Medicamentos IUM Primer Nivel",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-DIVIPOLA.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/DIVIPOLA"
      },
      "name" : "CodeSystem: Codification of the Political-Administrative Division of Colombia (Divipola)",
      "description" : "La División Político Administrativa de Colombia - DIVIPOLA Es una nomenclatura estandarizada, diseñada por el DANE para la identificación de Entidades Territoriales (departamentos, distritos y municipios), Áreas No Municipalizadas y Centros Poblados, mediante la asignación de un código numérico único a cada una de estas unidades territoriales.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianEthnicGroup.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianEthnicGroup"
      },
      "name" : "CodeSystem: Colombia Ethnic Group",
      "description" : "Codificación de clasificación general de grupos étnicos en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianDisabilityClassification.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianDisabilityClassification"
      },
      "name" : "CodeSystem: Colombian Disability Classification",
      "description" : "Codificación de clasificación general de discapacidad para pacientes en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianGenderIdentity.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianGenderIdentity"
      },
      "name" : "CodeSystem: Colombian Gender Identity",
      "description" : "Codificación de identidad de género en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianHealthcareLevel.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianHealthcareLevel"
      },
      "name" : "CodeSystem: Colombian Healthcare Level",
      "description" : "Sistema de codificación de nivel de complejidad de prestación de servicios de salud en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianLegalNatureType.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianLegalNatureType"
      },
      "name" : "CodeSystem: Colombian Legal Nature Type",
      "description" : "Sistema de codificación de naturaleza jurídica de organizaiciones en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianPersonIdentifier.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianPersonIdentifier"
      },
      "name" : "CodeSystem: Colombian Person Identifiers",
      "description" : "Codificación de tipos de identificaciones para personas en Colombia",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianProviderClass.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianProviderClass"
      },
      "name" : "CodeSystem: Colombian Provider Class",
      "description" : "Sistema de codificación de clases de organizaciones prestadoras de salud en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianResidenceZone.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianResidenceZone"
      },
      "name" : "CodeSystem: Colombian Residence Zone",
      "description" : "Codificación de zona de residencia en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-EntornoAtencion.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/EntornoAtencion"
      },
      "name" : "CodeSystem: Entorno donde se realiza la atención",
      "description" : "Sistema de codificación de entorno donde se realiza la atención",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianGenderGroup.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianGenderGroup"
      },
      "name" : "CodeSystem: Gender Group - Colombia",
      "description" : "Sistema de codificación de grupos de género aplicables a conceptos asistenciales (procedimientos, servicios, diagnósticos).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-GrupoServicios.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/GrupoServicios"
      },
      "name" : "CodeSystem: Grupo de Servicios",
      "description" : "Sistema de codificación de grupo de servicio o ámbito de prescripción o administración de una tecnología en salud.]",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-IUM.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/IUM"
      },
      "name" : "CodeSystem: Identificador Único de Medicamento (IUM) - Colombia",
      "description" : "Sistema de codificación de Identificador Único de Medicamento en Colombia (IUM).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ISO31661.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ISO31661"
      },
      "name" : "CodeSystem: ISO 3166-1",
      "description" : "ISO 3166-1 es un sistema de codificación para los nombres de países.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ColombianTechModality.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ColombianTechModality"
      },
      "name" : "CodeSystem: Modalidad de realización de la tecnología de salud",
      "description" : "Sistema de codificación de modalidad de realización de la tecnología de salud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianTechModalityCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianTechModalityCodes"
      },
      "name" : "CodeSystem: Modalidad de realización de la tecnología de salud",
      "description" : "Sistema de codificación de modalidad de realización de la tecnología de salud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ParentescoAntecedente.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ParentescoAntecedente"
      },
      "name" : "CodeSystem: Parentesco del antecedente familiar",
      "description" : "Código de clasificación del parentesco del antecedente familiar",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-RETHUSqualification.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/RETHUSqualification"
      },
      "name" : "CodeSystem: RETHUS Qualification",
      "description" : "Code system for qualification of professional or technical competencies of healthcare practitioners.\r\n\r\n[ES: Sistema de codificación de cualificación de las competencias de los profesionales de salud.]",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-CUPS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/CUPS"
      },
      "name" : "CodeSystem: Unified Classification of Health Procedures - Colombia",
      "description" : "Clasificación Única de Procedimientos en Salud",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-CUMS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/CUMS"
      },
      "name" : "CodeSystem: Unique Medication Codes - Colombia",
      "description" : "Sistema de codificación de Código Único de Medicamentos en Colombia (CUMS).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-VAD.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/VAD"
      },
      "name" : "CodeSystem: Vía de Administración de Dosis (VAD)",
      "description" : "Sistema de codificación de vía de administración de dosis de un medicamento (VAD).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-service-complexity-coomeva.html"
      }],
      "reference" : {
        "reference" : "ValueSet/service-complexity-coomeva"
      },
      "name" : "Complejidad del servicio - Coomeva",
      "description" : "Catálogo propuesto para complejidad del servicio. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-service-complexity-coomeva.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/service-complexity-coomeva"
      },
      "name" : "Complejidad del servicio - Coomeva",
      "description" : "Catálogo propuesto para complejidad del servicio. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-service-complexity-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/service-complexity-coomeva"
      },
      "name" : "Complejidad operativa - Coomeva",
      "description" : "Complejidad operativa. Baja, media o alta según el catálogo de origen. No se declara equivalencia con niveles I a IV del RDA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-communication-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/communication-coomeva"
      },
      "name" : "Comunicación clínica - Coomeva",
      "description" : "Registro del intercambio de un mensaje, con asunto y destinatarios, cuando el escenario requiere notificación.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Communication"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Communication-communication-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Communication/communication-ejemplo-1"
      },
      "name" : "Comunicación clínica — escenario 1",
      "description" : "Ejemplo completamente sintético de comunicación clínica — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/communication-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Communication"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Communication-communication-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Communication/communication-ejemplo-2"
      },
      "name" : "Comunicación clínica — escenario 2",
      "description" : "Ejemplo completamente sintético de comunicación clínica — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/communication-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-consent-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/consent-coomeva"
      },
      "name" : "Consentimiento - Coomeva",
      "description" : "Registro explícito de autorización con alcance, categoría, política y decisión. La preferencia de contacto no equivale a consentimiento.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Consent"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Consent-consent-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Consent/consent-ejemplo-1"
      },
      "name" : "Consentimiento — escenario 1",
      "description" : "Ejemplo completamente sintético de consentimiento — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/consent-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Consent"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Consent-consent-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Consent/consent-ejemplo-2"
      },
      "name" : "Consentimiento — escenario 2",
      "description" : "Ejemplo completamente sintético de consentimiento — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/consent-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-condition-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/condition-coomeva"
      },
      "name" : "Diagnóstico y problema - Coomeva",
      "description" : "Afirmación diagnóstica personal con código, estado clínico y verificación real. El rol principal o secundario se expresa en el encuentro.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-condition-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Condition/condition-ejemplo-1"
      },
      "name" : "Diagnóstico y problema — confirmado",
      "description" : "Ejemplo completamente sintético de diagnóstico y problema — confirmado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-condition-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Condition/condition-ejemplo-2"
      },
      "name" : "Diagnóstico y problema — provisional",
      "description" : "Ejemplo completamente sintético de diagnóstico y problema — provisional. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/condition-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-medication-dispense-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/medication-dispense-coomeva"
      },
      "name" : "Dispensación - Coomeva",
      "description" : "Entrega real de medicamento con prescripción autorizante, cantidad y fecha. Admite entregas parciales con identificadores propios.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationDispense"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationDispense-medication-dispense-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "MedicationDispense/medication-dispense-ejemplo-1"
      },
      "name" : "Dispensación — escenario 1",
      "description" : "Ejemplo completamente sintético de dispensación — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationDispense"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationDispense-medication-dispense-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "MedicationDispense/medication-dispense-ejemplo-2"
      },
      "name" : "Dispensación — escenario 2",
      "description" : "Ejemplo completamente sintético de dispensación — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-dispense-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-device-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/device-coomeva"
      },
      "name" : "Dispositivo - Coomeva",
      "description" : "Identificación del dispositivo que produce mediciones y asociación al paciente cuando se conoce.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-device-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Device/device-ejemplo-1"
      },
      "name" : "Dispositivo — escenario 1",
      "description" : "Ejemplo completamente sintético de dispositivo — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-device-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Device/device-ejemplo-2"
      },
      "name" : "Dispositivo — escenario 2",
      "description" : "Ejemplo completamente sintético de dispositivo — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-encounter-ambulatory-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/encounter-ambulatory-coomeva"
      },
      "name" : "Encuentro ambulatorio - Coomeva",
      "description" : "Especialización operacional por ámbito. Conserva estados en curso y finalizados; no declara derivación del perfil documental RDA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-ambulatory-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-ambulatory-ejemplo-2"
      },
      "name" : "Encuentro ambulatorio — en curso",
      "description" : "Ejemplo completamente sintético de encuentro ambulatorio — en curso. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-ambulatory-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-ambulatory-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-ambulatory-ejemplo-1"
      },
      "name" : "Encuentro ambulatorio — finalizado",
      "description" : "Ejemplo completamente sintético de encuentro ambulatorio — finalizado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-ambulatory-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-encounter-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/encounter-coomeva"
      },
      "name" : "Encuentro asistencial - Coomeva",
      "description" : "Encuentro operacional con ciclo de vida completo, paciente, prestador y sede. La proyección a documentos RDA requiere validar separadamente el perfil nacional correspondiente.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-ejemplo-2"
      },
      "name" : "Encuentro asistencial — en curso",
      "description" : "Ejemplo completamente sintético de encuentro asistencial — en curso. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-ejemplo-1"
      },
      "name" : "Encuentro asistencial — finalizado",
      "description" : "Ejemplo completamente sintético de encuentro asistencial — finalizado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-encounter-emergency-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/encounter-emergency-coomeva"
      },
      "name" : "Encuentro de urgencias - Coomeva",
      "description" : "Especialización operacional por ámbito. Conserva estados en curso y finalizados; no declara derivación del perfil documental RDA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-emergency-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-emergency-ejemplo-2"
      },
      "name" : "Encuentro de urgencias — en curso",
      "description" : "Ejemplo completamente sintético de encuentro de urgencias — en curso. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-emergency-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-emergency-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-emergency-ejemplo-1"
      },
      "name" : "Encuentro de urgencias — finalizado",
      "description" : "Ejemplo completamente sintético de encuentro de urgencias — finalizado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-emergency-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-encounter-hospitalization-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/encounter-hospitalization-coomeva"
      },
      "name" : "Encuentro hospitalario - Coomeva",
      "description" : "Especialización operacional por ámbito. Conserva estados en curso y finalizados; no declara derivación del perfil documental RDA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-hospitalization-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-hospitalization-ejemplo-2"
      },
      "name" : "Encuentro hospitalario — en curso",
      "description" : "Ejemplo completamente sintético de encuentro hospitalario — en curso. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-hospitalization-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-encounter-hospitalization-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Encounter/encounter-hospitalization-ejemplo-1"
      },
      "name" : "Encuentro hospitalario — finalizado",
      "description" : "Ejemplo completamente sintético de encuentro hospitalario — finalizado. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/encounter-hospitalization-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-service-setting-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/service-setting-coomeva"
      },
      "name" : "Entorno de atención ofertado - Coomeva",
      "description" : "Entorno de atención ofertado. Separa el lugar o entorno, incluida atención domiciliaria, de la modalidad tecnológica.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-episode-of-care-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/episode-of-care-coomeva"
      },
      "name" : "Episodio de seguimiento - Coomeva",
      "description" : "Agrupación longitudinal de encuentros de un paciente en un programa; no crea un episodio por cada consulta.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "EpisodeOfCare"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "EpisodeOfCare-episode-of-care-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "EpisodeOfCare/episode-of-care-ejemplo-1"
      },
      "name" : "Episodio de seguimiento — escenario 1",
      "description" : "Ejemplo completamente sintético de episodio de seguimiento — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/episode-of-care-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "EpisodeOfCare"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "EpisodeOfCare-episode-of-care-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "EpisodeOfCare/episode-of-care-ejemplo-2"
      },
      "name" : "Episodio de seguimiento — escenario 2",
      "description" : "Ejemplo completamente sintético de episodio de seguimiento — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/episode-of-care-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-specimen-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/specimen-coomeva"
      },
      "name" : "Espécimen - Coomeva",
      "description" : "Muestra biológica con tipo, sujeto, toma y vínculo a la orden; no exige fabricar un identificador de muestra.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Specimen"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Specimen-specimen-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Specimen/specimen-ejemplo-1"
      },
      "name" : "Espécimen — escenario 1",
      "description" : "Ejemplo completamente sintético de espécimen — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Specimen"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Specimen-specimen-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Specimen/specimen-ejemplo-2"
      },
      "name" : "Espécimen — escenario 2",
      "description" : "Ejemplo completamente sintético de espécimen — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/specimen-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-imaging-study-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/imaging-study-coomeva"
      },
      "name" : "Estudio de imágenes - Coomeva",
      "description" : "Estudio de imagen existente, identificado por sistema y UID DICOM cuando disponible, con estado propio independiente del informe.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ImagingStudy"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ImagingStudy-imaging-study-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "ImagingStudy/imaging-study-ejemplo-1"
      },
      "name" : "Estudio de imágenes — escenario 1",
      "description" : "Ejemplo completamente sintético de estudio de imágenes — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ImagingStudy"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ImagingStudy-imaging-study-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "ImagingStudy/imaging-study-ejemplo-2"
      },
      "name" : "Estudio de imágenes — escenario 2",
      "description" : "Ejemplo completamente sintético de estudio de imágenes — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/imaging-study-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionCountryCode.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionCountryCode"
      },
      "name" : "Extension: Country Code",
      "description" : "Extensión utilizada en el tipo de dato Address, utilizada para registrar el código de un país internacional (ISO 3166-1N).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionPatientDisability.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionPatientDisability"
      },
      "name" : "Extension: Disability",
      "description" : "Extension used in the Patient resource, to record the disability classification of the person.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionDivipolaDepartment.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionDivipolaDepartment"
      },
      "name" : "Extension: DivipolaDepartment",
      "description" : "Extension used in the Address.city element to register the DIVIPOLA code of the department.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionDivipolaMunicipality.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionDivipolaMunicipality"
      },
      "name" : "Extension: DivipolaMunicipality",
      "description" : "Extension used in the Address.city element to register the DIVIPOLA code of the municipality.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionFathersFamilyName.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionFathersFamilyName"
      },
      "name" : "Extension: FathersFamilyName",
      "description" : "Extension used in the HumanName.family element to record the person's first (or paternal) family name.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionBiologicalGender.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionBiologicalGender"
      },
      "name" : "Extension: GenderIdentity",
      "description" : "Extensión usada en el perfil PatientRDA, para registrar el sexo (género) biológico de la persona que desempeña el rol de paciente o usuario del sistema de salud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionPatientGenderIdentity.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionPatientGenderIdentity"
      },
      "name" : "Extension: GenderIdentity",
      "description" : "Extension used in the Patient resource, to record the gender identity of the person.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionMothersFamilyName.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionMothersFamilyName"
      },
      "name" : "Extension: MothersFamilyName",
      "description" : "The extension used in the HumanName.family element to record the person's second (or mother's) family name..",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionPatientNationality.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionPatientNationality"
      },
      "name" : "Extension: Nationality",
      "description" : "Extension used in the Patient resource to register the nationality of the person.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionPatientEthnicity.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionPatientEthnicity"
      },
      "name" : "Extension: PatientEthnicity",
      "description" : "Extension used in the Patient resource, to record the ethnic group of the person.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ExtensionResidenceZone.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ExtensionResidenceZone"
      },
      "name" : "Extension: ResidenceZone",
      "description" : "Extension used in the Patient.Address element, to register the area of residence (Urban | Rural).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-blood-group-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-blood-group-coomeva"
      },
      "name" : "Grupo sanguíneo - Coomeva",
      "description" : "Resultado ABO, Rh o combinado; código de prueba y valor no son intercambiables.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-blood-group-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-blood-group-ejemplo-1"
      },
      "name" : "Grupo sanguíneo — escenario 1",
      "description" : "Ejemplo completamente sintético de grupo sanguíneo — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-blood-group-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-blood-group-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-blood-group-ejemplo-2"
      },
      "name" : "Grupo sanguíneo — escenario 2",
      "description" : "Ejemplo completamente sintético de grupo sanguíneo — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-blood-group-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-lifestyle-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-lifestyle-coomeva"
      },
      "name" : "Hábitos y estilo de vida - Coomeva",
      "description" : "Observación atómica de hábitos o agrupador de observaciones; separa duración, frecuencia, calidad y puntajes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-lifestyle-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-lifestyle-ejemplo-1"
      },
      "name" : "Hábitos y estilo de vida — escenario 1",
      "description" : "Ejemplo completamente sintético de hábitos y estilo de vida — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-lifestyle-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-lifestyle-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-lifestyle-ejemplo-2"
      },
      "name" : "Hábitos y estilo de vida — escenario 2",
      "description" : "Ejemplo completamente sintético de hábitos y estilo de vida — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-lifestyle-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-medication-codes-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/medication-codes-coomeva-vs"
      },
      "name" : "Identificación de medicamentos - Coomeva",
      "description" : "Selección de conceptos para identificación de medicamentos. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-flag-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/flag-coomeva"
      },
      "name" : "Indicador persistente - Coomeva",
      "description" : "Señal persistente asociada al paciente; se diferencia de un evento puntual de alerta.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Flag"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Flag-flag-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Flag/flag-ejemplo-1"
      },
      "name" : "Indicador persistente — escenario 1",
      "description" : "Ejemplo completamente sintético de indicador persistente — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/flag-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Flag"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Flag-flag-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Flag/flag-ejemplo-2"
      },
      "name" : "Indicador persistente — escenario 2",
      "description" : "Ejemplo completamente sintético de indicador persistente — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/flag-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-diagnostic-report-imaging-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/diagnostic-report-imaging-coomeva"
      },
      "name" : "Informe de imágenes - Coomeva",
      "description" : "Informe radiológico con estudio de imagen, hallazgos y conclusión; no convierte impresión radiológica en diagnóstico confirmado.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-diagnostic-report-imaging-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/diagnostic-report-imaging-ejemplo-1"
      },
      "name" : "Informe de imágenes — escenario 1",
      "description" : "Ejemplo completamente sintético de informe de imágenes — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-imaging-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-diagnostic-report-imaging-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/diagnostic-report-imaging-ejemplo-2"
      },
      "name" : "Informe de imágenes — escenario 2",
      "description" : "Ejemplo completamente sintético de informe de imágenes — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-imaging-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-diagnostic-report-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/diagnostic-report-coomeva"
      },
      "name" : "Informe diagnóstico - Coomeva",
      "description" : "Informe que reúne resultados referenciados y conserva estado, emisión y conclusión separados de cada analito.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-diagnostic-report-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/diagnostic-report-ejemplo-1"
      },
      "name" : "Informe diagnóstico — escenario 1",
      "description" : "Ejemplo completamente sintético de informe diagnóstico — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-diagnostic-report-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/diagnostic-report-ejemplo-2"
      },
      "name" : "Informe diagnóstico — escenario 2",
      "description" : "Ejemplo completamente sintético de informe diagnóstico — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/diagnostic-report-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-immunization-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/immunization-coomeva"
      },
      "name" : "Inmunización - Coomeva",
      "description" : "Registro de aplicación o no realización de vacuna, lote y secuencia de dosis; no afirma aplicación cuando no ocurrió.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-immunization-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Immunization/immunization-ejemplo-1"
      },
      "name" : "Inmunización — aplicada",
      "description" : "Ejemplo completamente sintético de inmunización — aplicada. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-immunization-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Immunization/immunization-ejemplo-2"
      },
      "name" : "Inmunización — no realizada",
      "description" : "Ejemplo completamente sintético de inmunización — no realizada. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/immunization-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-contract-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/contract-coomeva"
      },
      "name" : "Instrumento contractual - Coomeva",
      "description" : "Contrato formal cuando se intercambia el instrumento; la vigencia de red continúa en OrganizationAffiliation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Contract"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Contract-contract-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Contract/contract-ejemplo-1"
      },
      "name" : "Instrumento contractual — escenario 1",
      "description" : "Ejemplo completamente sintético de instrumento contractual — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Contract"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Contract-contract-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Contract/contract-ejemplo-2"
      },
      "name" : "Instrumento contractual — escenario 2",
      "description" : "Ejemplo completamente sintético de instrumento contractual — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-questionnaire-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/questionnaire-coomeva"
      },
      "name" : "Instrumento de evaluación - Coomeva",
      "description" : "Definición versionada de instrumento, idioma y preguntas. Ejemplos sintéticos sin pretensión de instrumento clínico validado.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-questionnaire-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Questionnaire/questionnaire-ejemplo-1"
      },
      "name" : "Instrumento de evaluación — escenario 1",
      "description" : "Ejemplo completamente sintético de instrumento de evaluación — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Questionnaire"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Questionnaire-questionnaire-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Questionnaire/questionnaire-ejemplo-2"
      },
      "name" : "Instrumento de evaluación — escenario 2",
      "description" : "Ejemplo completamente sintético de instrumento de evaluación — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-medication-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/medication-coomeva"
      },
      "name" : "Medicamento - Coomeva",
      "description" : "Identidad del producto, forma e ingredientes; la concentración se expresa como razón, separada de la dosis.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Medication"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Medication-medication-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Medication/medication-ejemplo-1"
      },
      "name" : "Medicamento — escenario 1",
      "description" : "Ejemplo completamente sintético de medicamento — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Medication"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Medication-medication-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Medication/medication-ejemplo-2"
      },
      "name" : "Medicamento — escenario 2",
      "description" : "Ejemplo completamente sintético de medicamento — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-service-modality-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/service-modality-coomeva"
      },
      "name" : "Modalidad tecnológica de oferta - Coomeva",
      "description" : "Modalidad tecnológica de oferta. Modalidad según el catálogo RDA, que incluye intramural, extramural domiciliaria y telemedicina. No deducir una modalidad a partir del tipo de edificio.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-remote-monitoring-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-remote-monitoring-coomeva"
      },
      "name" : "Monitoreo remoto - Coomeva",
      "description" : "Medición remota con tiempo real, dispositivo y calidad técnica cuando se conocen. La presión arterial se representa con componentes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-remote-monitoring-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-remote-monitoring-ejemplo-1"
      },
      "name" : "Monitoreo remoto — frecuencia cardiaca",
      "description" : "Ejemplo completamente sintético de monitoreo remoto — frecuencia cardiaca. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-remote-monitoring-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-remote-monitoring-ejemplo-2"
      },
      "name" : "Monitoreo remoto — presión arterial",
      "description" : "Ejemplo completamente sintético de monitoreo remoto — presión arterial. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-remote-monitoring-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-device-metric-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/device-metric-coomeva"
      },
      "name" : "Métrica de dispositivo - Coomeva",
      "description" : "Canal o capacidad de medición de un equipo; no representa calidad de una observación individual.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DeviceMetric"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DeviceMetric-device-metric-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "DeviceMetric/device-metric-ejemplo-1"
      },
      "name" : "Métrica de dispositivo — escenario 1",
      "description" : "Ejemplo completamente sintético de métrica de dispositivo — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DeviceMetric"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DeviceMetric-device-metric-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "DeviceMetric/device-metric-ejemplo-2"
      },
      "name" : "Métrica de dispositivo — escenario 2",
      "description" : "Ejemplo completamente sintético de métrica de dispositivo — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-practitioner-nationality-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/practitioner-nationality-coomeva"
      },
      "name" : "Nacionalidad del profesional - Coomeva",
      "description" : "Nacionalidad del profesional. La extensión nacional de nacionalidad admite Patient y Person, pero no Practitioner. Se reutiliza el ValueSet nacional sin inferir nacionalidad desde residencia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-lifestyle-observation-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/lifestyle-observation-coomeva-vs"
      },
      "name" : "Observaciones de hábitos - Coomeva",
      "description" : "Selección de conceptos para observaciones de hábitos. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-coomeva"
      },
      "name" : "Observación clínica - Coomeva",
      "description" : "Afirmación o medición clínica fechada de un paciente; separa valor, interpretación, disponibilidad y motivo de ausencia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-ejemplo-1"
      },
      "name" : "Observación clínica — escenario 1",
      "description" : "Ejemplo completamente sintético de observación clínica — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-ejemplo-2"
      },
      "name" : "Observación clínica — escenario 2",
      "description" : "Ejemplo completamente sintético de observación clínica — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-occupation-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-occupation-coomeva"
      },
      "name" : "Ocupación del paciente - Coomeva",
      "description" : "Ocupación fechada; el encuentro es opcional en captura longitudinal. Reutiliza código y catálogo nacional sin forzar estado final.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-occupation-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-occupation-ejemplo-1"
      },
      "name" : "Ocupación del paciente — escenario 1",
      "description" : "Ejemplo completamente sintético de ocupación del paciente — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-occupation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-occupation-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-occupation-ejemplo-2"
      },
      "name" : "Ocupación del paciente — escenario 2",
      "description" : "Ejemplo completamente sintético de ocupación del paciente — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-occupation-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-healthcare-service-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/healthcare-service-coomeva"
      },
      "name" : "Oferta de servicios - Coomeva",
      "description" : "Oferta institucional de servicios con sedes, modalidad tecnológica, entorno y reglas de acceso.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "HealthcareService"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "HealthcareService-healthcare-service-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "HealthcareService/healthcare-service-ejemplo-1"
      },
      "name" : "Oferta de servicios — escenario 1",
      "description" : "Ejemplo completamente sintético de oferta de servicios — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "HealthcareService"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "HealthcareService-healthcare-service-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "HealthcareService/healthcare-service-ejemplo-2"
      },
      "name" : "Oferta de servicios — escenario 2",
      "description" : "Ejemplo completamente sintético de oferta de servicios — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/healthcare-service-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-service-request-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/service-request-coomeva"
      },
      "name" : "Orden de servicio - Coomeva",
      "description" : "Solicitud de procedimiento, laboratorio o imágenes, con prioridad y fecha prevista distintas de la ejecución.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ServiceRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ServiceRequest-service-request-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "ServiceRequest/service-request-ejemplo-1"
      },
      "name" : "Orden de servicio — escenario 1",
      "description" : "Ejemplo completamente sintético de orden de servicio — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ServiceRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ServiceRequest-service-request-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "ServiceRequest/service-request-ejemplo-2"
      },
      "name" : "Orden de servicio — escenario 2",
      "description" : "Ejemplo completamente sintético de orden de servicio — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/service-request-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-organization-payer-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/organization-payer-coomeva"
      },
      "name" : "Organización pagadora - Coomeva",
      "description" : "Pagador de cobertura; no clasifica automáticamente a Coomeva Medicina Prepagada como EPS.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-organization-payer-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Organization/organization-payer-ejemplo-1"
      },
      "name" : "Organización pagadora — escenario 1",
      "description" : "Ejemplo completamente sintético de organización pagadora — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-organization-payer-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Organization/organization-payer-ejemplo-2"
      },
      "name" : "Organización pagadora — escenario 2",
      "description" : "Ejemplo completamente sintético de organización pagadora — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-payer-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-organization-provider-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/organization-provider-coomeva"
      },
      "name" : "Organización prestadora - Coomeva",
      "description" : "Prestador con identidad institucional, NIT y REPS separados. La complejidad operativa se conserva sin convertirla automáticamente en nivel nacional.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-organization-provider-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Organization/organization-provider-ejemplo-1"
      },
      "name" : "Organización prestadora — escenario 1",
      "description" : "Ejemplo completamente sintético de organización prestadora — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-organization-provider-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Organization/organization-provider-ejemplo-2"
      },
      "name" : "Organización prestadora — escenario 2",
      "description" : "Ejemplo completamente sintético de organización prestadora — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/organization-provider-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-patient-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/patient-coomeva"
      },
      "name" : "Paciente - Coomeva",
      "description" : "Identidad, demografía y contactos del paciente. Admite identificadores institucionales adicionales y datos nacionales condicionales sin afirmar conformidad documental RDA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-patient-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Patient/patient-ejemplo-1"
      },
      "name" : "Paciente — identidad sintética 1",
      "description" : "Ejemplo completamente sintético de paciente — identidad sintética 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-patient-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Patient/patient-ejemplo-2"
      },
      "name" : "Paciente — identidad sintética 2",
      "description" : "Ejemplo completamente sintético de paciente — identidad sintética 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/patient-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-location-operation-period-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/location-operation-period-coomeva"
      },
      "name" : "Periodo de operación de la sede - Coomeva",
      "description" : "Periodo de operación de la sede. Representa apertura y cierre operativos; no vigencia del identificador REPS.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-related-person-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/related-person-coomeva"
      },
      "name" : "Persona relacionada - Coomeva",
      "description" : "Cuidador persistente vinculado a un paciente; el contacto no implica consentimiento.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-related-person-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/related-person-ejemplo-1"
      },
      "name" : "Persona relacionada — escenario 1",
      "description" : "Ejemplo completamente sintético de persona relacionada — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/related-person-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-related-person-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/related-person-ejemplo-2"
      },
      "name" : "Persona relacionada — escenario 2",
      "description" : "Ejemplo completamente sintético de persona relacionada — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/related-person-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-care-plan-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/care-plan-coomeva"
      },
      "name" : "Plan individual de atención - Coomeva",
      "description" : "Plan de atención individual asociado al paciente y sus actividades; no representa afiliación administrativa.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CarePlan"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CarePlan-care-plan-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "CarePlan/care-plan-ejemplo-1"
      },
      "name" : "Plan individual de atención — escenario 1",
      "description" : "Ejemplo completamente sintético de plan individual de atención — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/care-plan-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CarePlan"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CarePlan-care-plan-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "CarePlan/care-plan-ejemplo-2"
      },
      "name" : "Plan individual de atención — escenario 2",
      "description" : "Ejemplo completamente sintético de plan individual de atención — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/care-plan-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-medication-request-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/medication-request-coomeva"
      },
      "name" : "Prescripción - Coomeva",
      "description" : "Orden de un medicamento con estado real, prescriptor y pauta. Conserva CUM y granularidad del producto sin equivalencia automática a IUM.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationRequest-medication-request-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "MedicationRequest/medication-request-ejemplo-1"
      },
      "name" : "Prescripción — escenario 1",
      "description" : "Ejemplo completamente sintético de prescripción — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "MedicationRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "MedicationRequest-medication-request-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "MedicationRequest/medication-request-ejemplo-2"
      },
      "name" : "Prescripción — escenario 2",
      "description" : "Ejemplo completamente sintético de prescripción — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/medication-request-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-procedure-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/procedure-coomeva"
      },
      "name" : "Procedimiento - Coomeva",
      "description" : "Ejecución real o estado de un procedimiento, diferenciada de la oferta y la solicitud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-procedure-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Procedure/procedure-ejemplo-1"
      },
      "name" : "Procedimiento — escenario 1",
      "description" : "Ejemplo completamente sintético de procedimiento — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-procedure-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Procedure/procedure-ejemplo-2"
      },
      "name" : "Procedimiento — escenario 2",
      "description" : "Ejemplo completamente sintético de procedimiento — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/procedure-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-practitioner-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/practitioner-coomeva"
      },
      "name" : "Profesional - Coomeva",
      "description" : "Identidad y credenciales del profesional; los vínculos de red y especialidades ejercidas pertenecen al rol.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-practitioner-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Practitioner/practitioner-ejemplo-1"
      },
      "name" : "Profesional — identidad sintética 1",
      "description" : "Ejemplo completamente sintético de profesional — identidad sintética 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-practitioner-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Practitioner/practitioner-ejemplo-2"
      },
      "name" : "Profesional — identidad sintética 2",
      "description" : "Ejemplo completamente sintético de profesional — identidad sintética 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-blood-group-test-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/blood-group-test-coomeva-vs"
      },
      "name" : "Pruebas de grupo sanguíneo - Coomeva",
      "description" : "Selección de conceptos para pruebas de grupo sanguíneo. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-laboratory-test-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/laboratory-test-coomeva-vs"
      },
      "name" : "Pruebas y mediciones de laboratorio - Coomeva",
      "description" : "Selección de conceptos para pruebas y mediciones de laboratorio. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-promcoomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-promcoomeva"
      },
      "name" : "Puntaje de instrumento PROM - Coomeva",
      "description" : "Puntaje de instrumento con versión, fecha y algoritmo explícitos. No permite inferir respuestas individuales desde un total.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-promcoomeva-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-promcoomeva-ejemplo-1"
      },
      "name" : "Puntaje de instrumento PROM — escenario 1",
      "description" : "Ejemplo completamente sintético de puntaje de instrumento prom — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-promcoomeva-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-promcoomeva-ejemplo-2"
      },
      "name" : "Puntaje de instrumento PROM — escenario 2",
      "description" : "Ejemplo completamente sintético de puntaje de instrumento prom — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-promcoomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-promscore-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/promscore-coomeva-vs"
      },
      "name" : "Puntajes de instrumentos - Coomeva",
      "description" : "Selección de conceptos para puntajes de instrumentos. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-requires-authorization-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/requires-authorization-coomeva"
      },
      "name" : "Requiere autorización del pagador - Coomeva",
      "description" : "Requiere autorización del pagador. Regla de acceso al servicio; no representa aprobación individual.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-requires-order-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/requires-order-coomeva"
      },
      "name" : "Requiere orden clínica - Coomeva",
      "description" : "Requiere orden clínica. Regla de acceso a la oferta; no acredita que exista una orden individual.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-questionnaire-response-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/questionnaire-response-coomeva"
      },
      "name" : "Respuestas de evaluación - Coomeva",
      "description" : "Respuestas efectivamente capturadas a una versión de instrumento; no se reconstruyen desde puntajes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-questionnaire-response-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/questionnaire-response-ejemplo-1"
      },
      "name" : "Respuestas de evaluación — escenario 1",
      "description" : "Ejemplo completamente sintético de respuestas de evaluación — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "QuestionnaireResponse"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "QuestionnaireResponse-questionnaire-response-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "QuestionnaireResponse/questionnaire-response-ejemplo-2"
      },
      "name" : "Respuestas de evaluación — escenario 2",
      "description" : "Ejemplo completamente sintético de respuestas de evaluación — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/questionnaire-response-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-observation-laboratory-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/observation-laboratory-coomeva"
      },
      "name" : "Resultado de laboratorio - Coomeva",
      "description" : "Resultado atómico de laboratorio con código LOINC, valor o ausencia, unidades, rango y ejecutor. No confunde analito con CUPS.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-laboratory-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-laboratory-ejemplo-2"
      },
      "name" : "Resultado de laboratorio — resultado ausente",
      "description" : "Ejemplo completamente sintético de resultado de laboratorio — resultado ausente. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-observation-laboratory-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Observation/observation-laboratory-ejemplo-1"
      },
      "name" : "Resultado de laboratorio — resultado cuantitativo",
      "description" : "Ejemplo completamente sintético de resultado de laboratorio — resultado cuantitativo. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/observation-laboratory-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-blood-group-result-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/blood-group-result-coomeva-vs"
      },
      "name" : "Resultados de grupo ABO y Rh - Coomeva",
      "description" : "Selección de conceptos para resultados de grupo abo y rh. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-task-result-review-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/task-result-review-coomeva"
      },
      "name" : "Revisión clínica de resultado - Coomeva",
      "description" : "Actividad de revisión clínica con resultado, responsable y finalización verificable.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Task"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Task-task-result-review-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Task/task-result-review-ejemplo-1"
      },
      "name" : "Revisión clínica de resultado — escenario 1",
      "description" : "Ejemplo completamente sintético de revisión clínica de resultado — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Task"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Task-task-result-review-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Task/task-result-review-ejemplo-2"
      },
      "name" : "Revisión clínica de resultado — escenario 2",
      "description" : "Ejemplo completamente sintético de revisión clínica de resultado — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/task-result-review-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-practitioner-role-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/practitioner-role-coomeva"
      },
      "name" : "Rol del profesional - Coomeva",
      "description" : "Vinculación del profesional con organización, sedes, especialidades y servicios durante un periodo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "PractitionerRole"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "PractitionerRole-practitioner-role-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "PractitionerRole/practitioner-role-ejemplo-1"
      },
      "name" : "Rol del profesional — escenario 1",
      "description" : "Ejemplo completamente sintético de rol del profesional — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "PractitionerRole"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "PractitionerRole-practitioner-role-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "PractitionerRole/practitioner-role-ejemplo-2"
      },
      "name" : "Rol del profesional — escenario 2",
      "description" : "Ejemplo completamente sintético de rol del profesional — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/practitioner-role-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-location-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/location-coomeva"
      },
      "name" : "Sede - Coomeva",
      "description" : "Sede de atención con identificadores, ubicación territorial, horarios y periodo de operación.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Location"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Location-location-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Location/location-ejemplo-1"
      },
      "name" : "Sede — escenario 1",
      "description" : "Ejemplo completamente sintético de sede — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Location"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Location-location-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Location/location-ejemplo-2"
      },
      "name" : "Sede — escenario 2",
      "description" : "Ejemplo completamente sintético de sede — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/location-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-claim-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/claim-coomeva"
      },
      "name" : "Solicitud de autorización financiera - Coomeva",
      "description" : "Solicitud individual de autorización financiera; no representa la regla de acceso del catálogo de servicios.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Claim"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Claim-claim-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Claim/claim-ejemplo-1"
      },
      "name" : "Solicitud de autorización financiera — escenario 1",
      "description" : "Ejemplo completamente sintético de solicitud de autorización financiera — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/claim-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Claim"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Claim-claim-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Claim/claim-ejemplo-2"
      },
      "name" : "Solicitud de autorización financiera — escenario 2",
      "description" : "Ejemplo completamente sintético de solicitud de autorización financiera — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/claim-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-network-type-coomeva.html"
      }],
      "reference" : {
        "reference" : "ValueSet/network-type-coomeva"
      },
      "name" : "Tipo de relación de red - Coomeva",
      "description" : "Catálogo propuesto para tipo de relación de red. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-network-type-coomeva.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/network-type-coomeva"
      },
      "name" : "Tipo de relación de red - Coomeva",
      "description" : "Catálogo propuesto para tipo de relación de red. Sus códigos son institucionales de este borrador; requieren homologación antes de su uso productivo.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-provenance-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/provenance-coomeva"
      },
      "name" : "Trazabilidad y validación - Coomeva",
      "description" : "Registro de autoría, validación o revisión asociado a recursos y agentes. recorded es la fecha de registro y occurred la actividad real.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Provenance"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Provenance-provenance-ejemplo-1.html"
      }],
      "reference" : {
        "reference" : "Provenance/provenance-ejemplo-1"
      },
      "name" : "Trazabilidad y validación — escenario 1",
      "description" : "Ejemplo completamente sintético de trazabilidad y validación — escenario 1. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/provenance-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Provenance"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Provenance-provenance-ejemplo-2.html"
      }],
      "reference" : {
        "reference" : "Provenance/provenance-ejemplo-2"
      },
      "name" : "Trazabilidad y validación — escenario 2",
      "description" : "Ejemplo completamente sintético de trazabilidad y validación — escenario 2. Identificadores, personas, instituciones y datos clínicos son ficticios y se usan únicamente para ilustrar el perfil.",
      "exampleCanonical" : "https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/provenance-coomeva"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-CIUO88ACCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/CIUO88ACCodes"
      },
      "name" : "ValueSet: CIUO88AC Codes",
      "description" : "Conjunto de valores codificados según la Clasificación Internacional Uniforme de Ocupaciones Adaptada para Colombia (CIUO-88 A.C.).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ClaseTriageCodigos.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ClaseTriageCodigos"
      },
      "name" : "ValueSet: Clasificación de Triage.",
      "description" : "Código de clasificación del Triage para un encuentro de urgencias en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianDisabilityClassificationCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianDisabilityClassificationCodes"
      },
      "name" : "ValueSet: Colombian Disability ClassificationCodes",
      "description" : "Conjunto de valores codificados de clasificación general de discapacidad para pacientes en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianEthnicGroupCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianEthnicGroupCodes"
      },
      "name" : "ValueSet: Colombian Ethnic Group Codes",
      "description" : "Conjunto de valores codificados de clasificación general de grupos étnicos en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianGenderGroupCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianGenderGroupCodes"
      },
      "name" : "ValueSet: Colombian Gender group Codes",
      "description" : "Conjunto de valores codificados de género en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianGenderIdentityCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianGenderIdentityCodes"
      },
      "name" : "ValueSet: Colombian Gender Identity Codes",
      "description" : "Conjunto de valores codificados de identidad de género en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianHealthcareLevelCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianHealthcareLevelCodes"
      },
      "name" : "ValueSet: Colombian Healthcare Level",
      "description" : "Conjunto de valores codificados de de complejidad de prestación de servicios de salud en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianLegalNatureTypeCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianLegalNatureTypeCodes"
      },
      "name" : "ValueSet: Colombian Legal Nature Type",
      "description" : "Conjunto de valores codificados de naturaleza jurídica de organizaciones en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianPersonIdentifierCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianPersonIdentifierCodes"
      },
      "name" : "ValueSet: Colombian Person Identifier Codes",
      "description" : "Conjunto de valores codificados de tipos de identificaciones para personas en Colombia",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianProviderClassCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianProviderClassCodes"
      },
      "name" : "ValueSet: Colombian Provider Class",
      "description" : "Conjunto de valores codificados de tipos de organizaciones prestadoras de salud en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ColombianResidenceZoneCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ColombianResidenceZoneCodes"
      },
      "name" : "ValueSet: Colombian Residence Zone Codes",
      "description" : "Conjunto de valores codificados de zona de residencia en Colombia.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-CUPSProcedureCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/CUPSProcedureCodes"
      },
      "name" : "ValueSet: CUPS Procedures",
      "description" : "Conjunto de valores codificados colombianos de procedimientos de atención en salud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-DIVIPOLAdepartments.html"
      }],
      "reference" : {
        "reference" : "ValueSet/DIVIPOLAdepartments"
      },
      "name" : "ValueSet: DIVIPOLA Departments",
      "description" : "Conjunto de valores codificados para los departamentos de Colombia, según la codificación DIVIPOLA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-DIVIPOLAmunicipalities.html"
      }],
      "reference" : {
        "reference" : "ValueSet/DIVIPOLAmunicipalities"
      },
      "name" : "ValueSet: DIVIPOLA Municipalities",
      "description" : "SConjunto de valores codificados para los municipios de Colombia, según la codificación DIVIPOLA.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-EntornoAtencionCodigos.html"
      }],
      "reference" : {
        "reference" : "ValueSet/EntornoAtencionCodigos"
      },
      "name" : "ValueSet: Entorno donde se realiza la atención",
      "description" : "Conjunto de códigos de entorno donde se realiza la atención",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-GrupoServiciosCodigos.html"
      }],
      "reference" : {
        "reference" : "ValueSet/GrupoServiciosCodigos"
      },
      "name" : "ValueSet: Grupo de Servicios",
      "description" : "Sistema de codificación de grupo de servicio o ámbito de prescripción o administración de una tecnología en salud.]",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ICD10Codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ICD10Codes"
      },
      "name" : "ValueSet: ICD 10 Colombia",
      "description" : "Conjunto de valores codificados de clasificación internacional enfermedades y causa final de muerte (CIE-10).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-IUMCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/IUMCodes"
      },
      "name" : "ValueSet: Identificador Único de Medicamento (IUM) - Colombia",
      "description" : "Conjunto de valores codificados de Identificador Único de Medicamento en Colombia (IUM).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ISO31661N.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ISO31661N"
      },
      "name" : "ValueSet: Iso 3166 Part 1 Numeric Codes",
      "description" : "This value set defines the ISO 3166 Part 1 Numeric codes",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-IUMPrimerNivelCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/IUMPrimerNivelCodes"
      },
      "name" : "ValueSet: IUM Primer Nivel Codes",
      "description" : "Conjunto de valores codificados de medicamentos IUM Primer Nivel",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-VADCodigos.html"
      }],
      "reference" : {
        "reference" : "ValueSet/VADCodigos"
      },
      "name" : "ValueSet: Mipres Dosage Route",
      "description" : "Value Set for route of administration of a medication rug dose .\r\n\r\n[ES: Conjunto de valores codificados de vía de administración de medicamento.]",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ParentescoAntecedenteCodigos.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ParentescoAntecedenteCodigos"
      },
      "name" : "ValueSet: Parentesco del antecedente familiar",
      "description" : "Código de clasificación del parentesco del antecedente familiar",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-RETHUSqualificationCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/RETHUSqualificationCodes"
      },
      "name" : "ValueSet: RETHUS Qualification Codes",
      "description" : "Conjunto de valores codificados de cualificación de las competencias de los profesionales de salud.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-remote-measurement-coomeva-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/remote-measurement-coomeva-vs"
      },
      "name" : "Variables de monitoreo remoto - Coomeva",
      "description" : "Selección de conceptos para variables de monitoreo remoto. Conserva los sistemas de origen y no redefine sus códigos.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-promalgorithm-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/promalgorithm-coomeva"
      },
      "name" : "Versión de la regla de puntuación - Coomeva",
      "description" : "Versión de la regla de puntuación. Identifica nombre y versión del algoritmo realmente utilizado; no se deduce del puntaje ni crea respuestas de cuestionario.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-address-zone-coomeva.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/address-zone-coomeva"
      },
      "name" : "Zona territorial de la dirección - Coomeva",
      "description" : "Zona territorial de la dirección. La extensión RDA ResidenceZone sólo admite Patient.address; esta extensión permite los contextos operacionales adicionales.",
      "exampleBoolean" : false
    }],
    "page" : {
      "extension" : [{
        "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
        "valueCode" : "informative"
      },
      {
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-page-name",
        "valueUrl" : "toc.html"
      }],
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "extension" : [{
          "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
          "valueCode" : "informative"
        },
        {
          "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-page-name",
          "valueUrl" : "index.html"
        }],
        "nameUrl" : "index.html",
        "title" : "Inicio",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/vendor/rda-1.0.3"
    },
    {
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "template/config"
    },
    {
      "code" : "path-pages",
      "value" : "input/assets"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
