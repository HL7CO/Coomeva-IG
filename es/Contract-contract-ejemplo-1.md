# Instrumento contractual — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Contract: Instrumento contractual — escenario 1



## Resource Content

```json
{
  "resourceType" : "Contract",
  "id" : "contract-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-CONTRATO-001"
  }],
  "status" : "executed",
  "issued" : "2026-01-01",
  "applies" : {
    "start" : "2026-01-01",
    "end" : "2026-12-31"
  },
  "subject" : [{
    "reference" : "Organization/organization-provider-ejemplo-1"
  }],
  "title" : "Contrato sintético de prestación"
}

```
