# CodeSystem: Codificación de medicamentos MIPRES - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Codificación de medicamentos MIPRES 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: IUM Primer Nivel Codes](ValueSet-IUMPrimerNivelCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "IUMPrimerNivel",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/IUMPrimerNivel",
  "version" : "0.1.0",
  "name" : "IUMPrimerNivel",
  "title" : "CodeSystem: Codificación de medicamentos MIPRES",
  "status" : "active",
  "experimental" : false,
  "date" : "2023-07-30",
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
  "description" : "Sistema de codificación de Medicamentos IUM Primer Nivel",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de códigos de medicamentos IUM Primer Nivel",
  "copyright" : "MinSalud Colombia, CCBY4.0 2021+",
  "caseSensitive" : true,
  "content" : "fragment",
  "concept" : [{
    "code" : "1A102244",
    "display" : "AGUA ESTERIL 1-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1A103593",
    "display" : "AMIKACINA 250-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1A105281",
    "display" : "ALBUMINA 2-mg/1- U POLVOS PARA RECONSTITUIR"
  },
  {
    "code" : "1B103311",
    "display" : "BROMURO DE ROCURONIO 10-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1B105613",
    "display" : "BETIATIDA 1-mg/1- U POLVOS PARA RECONSTITUIR"
  },
  {
    "code" : "1C100130",
    "display" : "CEFRADINA 5000-mg/100- ml POLVOS PARA RECONSTITUIR ORAL "
  },
  {
    "code" : "1C100132",
    "display" : "CLINDAMICINA 150-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1C101308",
    "display" : "CITRATO DE GALIO "
  },
  {
    "code" : "1C101586",
    "display" : "CALCIO GLUCONATO 10-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1C102649",
    "display" : "ACIDO CROMOGLICICO 40-mg/1- ml OTRAS SOLUCIONES OFTALMICA "
  },
  {
    "code" : "1C104785",
    "display" : "CEFRADINA 1000-mg/1- U POLVOS PARA RECONSTITUIR INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1C104947",
    "display" : "CASSIA ANGUSTIFOLIA HOJA 200-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1D100087",
    "display" : "DOCETAXEL 10-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1D100888",
    "display" : "DOPAMINA 40-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1D102547",
    "display" : "DEXTROSA 50-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1D104391",
    "display" : "DEXTROSA 100-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1D105553",
    "display" : "DOXOFILINA 2000-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1E104099",
    "display" : "ERITROMICINA 500-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1F101591",
    "display" : "FUROSEMIDA 10-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1F102055",
    "display" : "FACTOR IX 50-UI/1- ml POLVOS PARA RECONSTITUIR INTRAVENOSA "
  },
  {
    "code" : "1F103778",
    "display" : "FIEBRE TIFOIDEA, ANTIGENO DE POLISACARIDO PURIFICADO 0.0500-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR SUBCUTANEA "
  },
  {
    "code" : "1G104303",
    "display" : "GUAIFENESINA 2000-mg/100- ml OTRAS SOLUCIONES ORAL "
  },
  {
    "code" : "1G105713",
    "display" : "GINKGO BILOBA HOJAS 40-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "1H102210",
    "display" : "HIDROCLOROTIAZIDA 25-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1H104622",
    "display" : "HIDROXICARBAMIDA 500-mg/1- U CAPSULAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1I101203",
    "display" : "ITRACONAZOL 1000-mg/100- ml OTRAS SOLUCIONES ORAL "
  },
  {
    "code" : "1I101770",
    "display" : "ISOTRETINOINA 20-mg/1- U CAPSULAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1I101796",
    "display" : "IODURO "
  },
  {
    "code" : "1I106252",
    "display" : "INTERFERON BETA-1A 0.0880-mg/1- ml OTRAS SOLUCIONES SUBCUTANEA "
  },
  {
    "code" : "1K103325",
    "display" : "KETOPROFENO 50-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR "
  },
  {
    "code" : "1L100565",
    "display" : "LIDOCAINA 10-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1M100215",
    "display" : "METOPROLOL 100-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1M100295",
    "display" : "MINOXIDIL 5000-mg/100- ml OTRAS SOLUCIONES TOPICA "
  },
  {
    "code" : "1M100526",
    "display" : "MEBEVERINA 200-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1M100606",
    "display" : "MIDAZOLAM 5-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1M101422",
    "display" : "METAMIZOL 400-mg/1- ml OTRAS SOLUCIONES INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1M103584",
    "display" : "METRONIDAZOL 5000-mg/100- ml SUSPENSION ORAL "
  },
  {
    "code" : "1M103845",
    "display" : "MISOPROSTOL 200-µg/1- U TABLETAS DE LIBERACION NO MODIFICADA VAGINAL "
  },
  {
    "code" : "1N100236",
    "display" : "NIMESULIDA 1000-mg/100- ml SUSPENSION ORAL "
  },
  {
    "code" : "1N101470",
    "display" : "NITROFURAZONA 0.2000-g/100- g UNGÜENTO TOPICA "
  },
  {
    "code" : "1O103225",
    "display" : "OXACILINA 1000-mg/1- U POLVOS PARA RECONSTITUIR INTRAMUSCULAR INTRAVENOSA "
  },
  {
    "code" : "1O104757",
    "display" : "OXCARBAZEPINA 6000-mg/100- ml SUSPENSION ORAL "
  },
  {
    "code" : "1O105823",
    "display" : "ORNITINA 3-g/1- U GRANULOS DE LIBERACION MODIFICADA"
  },
  {
    "code" : "1O105824",
    "display" : "ORNITINA 500-g/1- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1P102378",
    "display" : "PENTOBARBITAL 50-mg/1- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1P103103",
    "display" : "PROXIMETACAINA 5-mg/1- ml OTRAS SOLUCIONES OFTALMICA "
  },
  {
    "code" : "1P104819",
    "display" : "PERMETRINA 1000-mg/100- ml JABONES Y CHAMPU"
  },
  {
    "code" : "1P105005",
    "display" : "PIRANTEL 250-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "1P105032",
    "display" : "PIPERACINA 20000-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1P105048",
    "display" : "PODOFILINA 20000-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1P105084",
    "display" : "POTASIO CLORURO 2-mEq/1- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1R100920",
    "display" : "RANITIDINA 150-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1S100707",
    "display" : "SERTRALINA 50-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1S102255",
    "display" : "SULFADIAZINA 1000-mg/100- g CREMA TOPICA "
  },
  {
    "code" : "1S102502",
    "display" : "SALBUTAMOL 100-µg/1- Dosis AEROSOL INHALATORIA "
  },
  {
    "code" : "1S104003",
    "display" : "SUCRALFATO 20000-mg/100- ml SUSPENSION ORAL "
  },
  {
    "code" : "1T100818",
    "display" : "TIMOLOL 5-mg/1- ml OTRAS SOLUCIONES CONJUNTIVAL "
  },
  {
    "code" : "1T101449",
    "display" : "TECNECIO"
  },
  {
    "code" : "1T103389",
    "display" : "TOCOFEROL ALFA 400-UI/1- U CAPSULAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1T104879",
    "display" : "TRICLOSAN 200-mg/100- g POLVOS PARA NO RECONSTITUIR TOPICA "
  },
  {
    "code" : "1T104886",
    "display" : "TRIMEBUTINA 1333-mg/100- ml POLVOS PARA RECONSTITUIR"
  },
  {
    "code" : "1T104930",
    "display" : "TIOMERSAL 100-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "1T104938",
    "display" : "TOCOFEROL ALFA 100-UI/1- U CAPSULAS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "1V104238",
    "display" : "VALERATO DE ESTRADIOL 2-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "1Z104640",
    "display" : "ZIDOVUDINA 10-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "1Z104841",
    "display" : "ZIDOVUDINA 1000-mg/100- ml OTRAS SOLUCIONES"
  },
  {
    "code" : "2A100352",
    "display" : "ALUMINIO HIDROXIDO 4000-mg/100- ml/MAGNESIO HIDROXIDO 4000-mg/100- ml/SIMETICONA 400-mg/100- ml SUSPENSION ORAL "
  },
  {
    "code" : "2A101966",
    "display" : "ALCANFOR 5-g/100- g/EUCALIPTOL 1.5000-g/100- g/MENTOL 2.9000-g/100- g UNGÜENTO TOPICA "
  },
  {
    "code" : "2A102283",
    "display" : "ALCOHOL ISOPROPILICO 63.6400-mg/100- ml/YODO 602-mg/100- ml OTRAS SOLUCIONES TOPICA "
  },
  {
    "code" : "2A103302",
    "display" : "ALCANFOR 3-g/100- g/MENTOL 4-g/100- g/METILO SALICILATO 14-g/100- g UNGÜENTO TOPICA "
  },
  {
    "code" : "2A105189",
    "display" : "AMLODIPINO 5-mg/1- U/HIDROCLOROTIAZIDA 12.5000-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "2A105204",
    "display" : "AMLODIPINO 10-mg/1- U/HIDROCLOROTIAZIDA 25-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "2A105934",
    "display" : "AMBROXOL 300-mg/100- ml/CLENBUTEROL 0.2000-mg/100- ml OTRAS SOLUCIONES ORAL "
  },
  {
    "code" : "2C100051",
    "display" : "CLOTRIMAZOL 1-g/100- g/DEXAMETASONA 0.0400-g/100- g/NEOMICINA 0.5000-g/100- g CREMA TOPICA "
  },
  {
    "code" : "2C101130",
    "display" : "CARBIDOPA 25-mg/1- U/LEVODOPA 250-mg/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "2C105214",
    "display" : "CALCIO 315-mg/1- U/COLECALCIFEROL 200-UI/1- U TABLETAS DE LIBERACION NO MODIFICADA ORAL "
  },
  {
    "code" : "2C105507",
    "display" : "CLORFENAMINA 2-mg/1- U/FENILEFRINA 10-mg/1- U/PARACETAMOL 500-mg/1- U GRANULOS DE LIBERACION NO MODIFICADA"
  },
  {
    "code" : "2D104398",
    "display" : "DEXTROSA 50-mg/1- ml/SODIO CLORURO 3.3000-mg/1- ml OTRAS SOLUCIONES INTRAVENOSA "
  },
  {
    "code" : "2F103194",
    "display" : "FLUTICASONA 500-µg/1- U/SALMETEROL 50-µg/1- U POLVOS PARA NO RECONSTITUIR INHALATORIA BUCAL "
  },
  {
    "code" : "2F105694",
    "display" : "FLUTICASONA 100-µg/1- Dosis/SALMEFAMOL 50-µg/1- Dosis POLVOS PARA RECONSTITUIR"
  },
  {
    "code" : "2M101124",
    "display" : "MENTOL 10-g/100- g/METILO SALICILATO 15-g/100- g CREMA TOPICA "
  },
  {
    "code" : "3A104241",
    "display" : "APROTININA 3000-UI/1- U/CALCIO CLORURO 17.7000-mg/1- U/FACTOR XIII 180-UI/1- U/FIBRINOGENO 270-mg/1- U/TROMBINA 1500-UI/1- U POLVOS PARA RECONSTITUIR TOPICA "
  },
  {
    "code" : "3A104242",
    "display" : "APROTININA 1000-UI/1- U/CALCIO CLORURO 5.9000-mg/1- U/FACTOR XIII 60-UI/1- U/FIBRINOGENO 90-mg/1- U/TROMBINA 500-UI/1- U POLVOS PARA RECONSTITUIR TOPICA "
  }]
}

```
