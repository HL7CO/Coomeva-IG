# Dispositivo — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Device: Dispositivo — escenario 1



## Resource Content

```json
{
  "resourceType" : "Device",
  "id" : "device-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/device",
    "value" : "SYN-001"
  }],
  "status" : "active",
  "manufacturer" : "Fabricante ficticio",
  "modelNumber" : "MODELO-DEMO",
  "patient" : {
    "reference" : "Patient/patient-ejemplo-1"
  }
}

```
