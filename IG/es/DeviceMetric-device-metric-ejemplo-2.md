# Métrica de dispositivo — escenario 2 - Guía de Implementación Coomeva v0.1.0

## Ejemplo DeviceMetric: Métrica de dispositivo — escenario 2



## Resource Content

```json
{
  "resourceType" : "DeviceMetric",
  "id" : "device-metric-ejemplo-2",
  "meta" : {
    "profile" : ["https://salud.coomeva.com.co/interoperabilidad/IG/StructureDefinition/device-metric-coomeva"]
  },
  "language" : "es-CO",
  "type" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "85354-9"
    }]
  },
  "source" : {
    "reference" : "Device/device-ejemplo-2"
  },
  "operationalStatus" : "on",
  "category" : "measurement"
}

```
