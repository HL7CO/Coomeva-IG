# Dispositivo — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo Device: Dispositivo — escenario 2



## Resource Content

```json
{
  "resourceType" : "Device",
  "id" : "device-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-coomeva"]
  },
  "language" : "es-CO",
  "identifier" : [{
    "system" : "https://salud.coomeva.com.co/interoperabilidad/IG/NamingSystem/device",
    "value" : "SYN-002"
  }],
  "status" : "active",
  "manufacturer" : "Fabricante ficticio",
  "modelNumber" : "MODELO-DEMO",
  "patient" : {
    "reference" : "Patient/patient-ejemplo-2"
  }
}

```
