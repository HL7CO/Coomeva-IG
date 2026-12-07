# Métrica de dispositivo — escenario 1 - Guía de Implementación Coomeva v0.1.0

## Ejemplo DeviceMetric: Métrica de dispositivo — escenario 1



## Resource Content

```json
{
  "resourceType" : "DeviceMetric",
  "id" : "device-metric-ejemplo-1",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva"]
  },
  "language" : "es-CO",
  "type" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "8867-4"
    }]
  },
  "source" : {
    "reference" : "Device/device-ejemplo-1"
  },
  "operationalStatus" : "on",
  "category" : "measurement"
}

```
