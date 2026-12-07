# Instrumento contractual — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Contract: Instrumento contractual — escenario 2



## Resource Content

```json
{
  "resourceType" : "Contract",
  "id" : "contract-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/contract-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/organization",
    "value" : "SYN-CONTRATO-002"
  }],
  "status" : "executed",
  "issued" : "2026-01-01",
  "applies" : {
    "start" : "2026-01-01",
    "end" : "2026-12-31"
  },
  "subject" : [{
    "reference" : "Organization/organization-provider-ejemplo-2"
  }],
  "title" : "Contrato sintético de prestación"
}

```
