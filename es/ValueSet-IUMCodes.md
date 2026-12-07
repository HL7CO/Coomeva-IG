# ValueSet: Identificador Único de Medicamento (IUM) - Colombia - Guía de Implementación Coomeva v0.1.0

## ValueSet: ValueSet: Identificador Único de Medicamento (IUM) - Colombia 

 **References** 

* Included into [Identificación de medicamentos - Coomeva](ValueSet-medication-codes-coomeva-vs.md)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "IUMCodes",
  "url" : "https://fhir.minsalud.gov.co/rda/ValueSet/IUMCodes",
  "version" : "0.1.0",
  "name" : "IUMCodes",
  "title" : "ValueSet: Identificador Único de Medicamento (IUM) - Colombia",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-06-20",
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
  "description" : "Conjunto de valores codificados de Identificador Único de Medicamento en Colombia (IUM).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este conjunto de valores codificados se utiliza para el registro de Identificador Único de Medicamento en Colombia (IUM).",
  "copyright" : "MinSalud Colombia, CCBY4.0 2021+",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.minsalud.gov.co/rda/CodeSystem/IUM",
      "concept" : [{
        "code" : "1A1000101000100",
        "display" : "ASFOTASA ALFA 40mg/1 ml OTRAS SOLUCIONES SUBCUTANEA (STRENSIQ) VIAL 0.3000 ml/CAJA X 1"
      },
      {
        "code" : "1B1006821001104",
        "display" : "BETAHISTINA 24mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (MK) TABLETA 1 U/CAJA X 20"
      },
      {
        "code" : "1A1016441005100",
        "display" : "AMLODIPINO 10 mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LA SANTE) TABLETA 1 U/CAJA X 10"
      },
      {
        "code" : "1A1000141000100",
        "display" : "ATALURENO 250mg/1 U GRANULOS CONVENCIONALES ORAL (TRANSLARNA) SOBRE 1 U/CAJA X 30"
      },
      {
        "code" : "1A1000281000100",
        "display" : "AZULDEMETILENO 10mg/1 ml OTRAS SOLUCIONES INTRAVENOSA (HB METHYLBLUE) AMPOLLA 5 ml/CAJA X 10"
      },
      {
        "code" : "1A1000321000100",
        "display" : "ANAKINRA 149.2500mg/1 ml OTRAS SOLUCIONES SUBCUTANEA (KINERET) JERINGA 0.6700 ml/CAJA X 28"
      },
      {
        "code" : "1A1016451001100",
        "display" : "ARGININA 500mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (LARGININE) CAPSULA 1 U/FRASCO X 100"
      },
      {
        "code" : "1A1000671000100",
        "display" : "AZTREONAM 1000mg/1 U POLVOS PARA RECONSTITUIR INTRAMUSCULAR INTRAVENOSA (AZBIOS) VIAL 1 U/CAJA X 1"
      },
      {
        "code" : "1A1016461000100",
        "display" : "ALERGENO CACAHUETE 130000PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016541000100",
        "display" : "ALERGENO BOS SP 50µg/1 ml OTRAS SOLUCIONES CUTANEA (PRICK TEST) VIAL 2.5000 ml/VIAL X 1"
      },
      {
        "code" : "1A1016551000100",
        "display" : "ALERGENO PERIPLANETA AMERICANA 80000PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016561000100",
        "display" : "ALERGENO ALMENDRA 10666PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016571000100",
        "display" : "ALERGENO CACAO 120000PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016581000100",
        "display" : "ALERGENO GAMBA 37500PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016591000100",
        "display" : "ALERGENO CASEINA 453333PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1A1016601000100",
        "display" : "ALERGENO TRITICUM AESTIVUM 60000PNU/1 ml OTRAS SOLUCIONES CUTANEA (ASAC PHARMA & IPI) VIAL 30 ml/VIAL X 1"
      },
      {
        "code" : "1D1002451013100",
        "display" : "DULOXETINA 30mg/1 U CAPSULAS DE LIBERACION MODIFICADA ORAL (MK) CAPSULA 1 U/CAJA X 2"
      },
      {
        "code" : "1A1000821000100",
        "display" : "APOMORFINA 5mg/1 ml OTRAS SOLUCIONES INTRAVENOSA (LEGRAND&DACEPTON) VIAL 20 ml/CAJA X 1"
      },
      {
        "code" : "1C1008571018103",
        "display" : "CIPROFLOXACINO 500mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (BIROSIN) TABLETA 1 U/CAJA X 100 (N.A)"
      },
      {
        "code" : "1H1044081000118",
        "display" : "HIDROCLOROTIAZIDA 12.5000mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (MK) TABLETA 1 U/CAJA X 30"
      },
      {
        "code" : "1D1043691000100",
        "display" : "DEXTROSA 0.0500g/1 ml OTRAS SOLUCIONES INTRAVENOSA (BAXTER) BOLSA 250 ml/BOLSA X 1"
      },
      {
        "code" : "1D1002451013104",
        "display" : "DULOXETINA 30mg/1 U CAPSULAS DE LIBERACION MODIFICADA ORAL (MK) CAPSULA 1 U/CAJA X 100"
      },
      {
        "code" : "1E1047351000103",
        "display" : "EDOXABAN 30mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LIXIANA) TABLETA 1 U/CAJA X 2"
      },
      {
        "code" : "1E1055741000100",
        "display" : "ERITROMICINA 2000mg/100 ml LOCION TOPICA (BONAC) FRASCO 60 ml/CAJA X 1"
      },
      {
        "code" : "1L1012291005103",
        "display" : "LACOSAMIDA 50mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LAKOMID) TABLETA 1 U/CAJA X 28"
      },
      {
        "code" : "1A1000821001109",
        "display" : "APOMORFINA 5mg/1 ml OTRAS SOLUCIONES SUBCUTANEA (LEGRAND&DACEPTON) VIAL 20 ml/CAJA X 30"
      },
      {
        "code" : "1E1056091000100",
        "display" : "ETAMBUTOL 400mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (ECOX) TABLETA 1 U/CAJA X 30"
      },
      {
        "code" : "1L1012291007100",
        "display" : "LACOSAMIDA 50mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LACASA) TABLETA 1 U/CAJA X 30"
      },
      {
        "code" : "1H1044161000100",
        "display" : "HIDROSMINA 200 mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (VENOSMIL) CAPSULA 1 U/CAJA X 20"
      },
      {
        "code" : "1A1017281000100",
        "display" : "ACICLOVIR 800mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LA SANTE) TABLETA 1 U/CAJA X 10"
      },
      {
        "code" : "1A1001061005101",
        "display" : "ANAGRELIDA 0.5000mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (GRALIDEX) CAPSULA 1 U/CAJA X 21"
      },
      {
        "code" : "1H1044971000100",
        "display" : "HIERRO 25 mg/1 ml OTRAS SOLUCIONES ORAL (FERROPROFF) FRASCO 20 ml/FRASCO X 1"
      },
      {
        "code" : "1M1008581004111",
        "display" : "MONTELUKAST 10 mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (MK) TABLETA 1 U/CAJA X 30"
      },
      {
        "code" : "1Y1032941000101",
        "display" : "YODO 10000mg/100 ml OTRAS SOLUCIONES TOPICA (IODOCLOR) FRASCO 60 ml/FRASCO X 1"
      },
      {
        "code" : "1M1010031003100",
        "display" : "MELOXICAM 7.5000mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (XICANDOL) CAPSULA 1 U/CAJA X 2 (N/A)"
      },
      {
        "code" : "1M1013011001100",
        "display" : "ACIDO MICOFENOLICO 360mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (MYFORTIC) TABLETA 1 U/CAJA X 120"
      },
      {
        "code" : "1O1027391007102",
        "display" : "OMEPRAZOL 40 mg/1 U POLVOS PARA RECONSTITUIR INTRAVENOSA (TAXIDE) VIAL 1 U/CAJA X 10"
      },
      {
        "code" : "1I1030991018100",
        "display" : "INMUNOGLOBULINA 50mg/1 ml OTRAS SOLUCIONES INTRAVENOSA (LIVGAMMA) VIAL 50 ml/CAJA X 1"
      },
      {
        "code" : "1D1025641000105",
        "display" : "DEFERASIROX 125mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (JEDOXRED) TABLETA 1 U/CAJA X 4"
      },
      {
        "code" : "1L1042001000118",
        "display" : "LEVOTIROXINA 150µg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (SIEGFRIED&TIROXIN) TABLETA 1 U/CAJA X 275"
      },
      {
        "code" : "1H1007001005103",
        "display" : "ACIDO HIALURONICO 4mg/1 ml OTRAS SOLUCIONES OFTALMICA (HIALUB UD) ENVASE 0.5000 ml/CAJA X 15 (NA)"
      },
      {
        "code" : "1P1008851012103",
        "display" : "PARACETAMOL 500mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (FIREXIFEN) TABLETA 1 U/CAJA X 250"
      },
      {
        "code" : "1A1037061004100",
        "display" : "ACETILCISTEINA 600mg/1 U POLVOS PARA RECONSTITUIR ORAL (GENFAR) SOBRE 1 U/CAJA X 10"
      },
      {
        "code" : "1A1013511002105",
        "display" : "AZITROMICINA 4000mg/100 ml POLVOS PARA RECONSTITUIR ORAL (MOMENTA FARMACEUTICA) FRASCO 15 ml/CAJA X 1"
      },
      {
        "code" : "2D1059451001100",
        "display" : "DESLORATADINA 2.5000mg/1 U/FENILEFRINA 10mg/1 U/IBUPROFENO 400mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (BUCOXOL GRIP MAX) CAPSULA 1 U/CAJA X 10"
      },
      {
        "code" : "1A1038391000104",
        "display" : "ACIDO ACETIL SALICILICO 100mg/1 U TABLETAS DE LIBERACION MODIFICADA ORAL (MK) TABLETA 1 U/CAJA X 30 (INSERTO)"
      },
      {
        "code" : "1A1043971000104",
        "display" : "ACEITE VEGETAL 200 mg/1 ml OTRAS EMULSIONES INTRAVENOSA (CLINOLEIC) BOLSA 1000 mg/BOLSA X 1"
      },
      {
        "code" : "1A1044301000100",
        "display" : "ALCOHOL ISOPROPILICO 63 g/100 g GELES y JALEAS TOPICA (SUPRAGEL) FRASCO 240 ml/CAJA X 72"
      },
      {
        "code" : "1D1036891003102",
        "display" : "DAPTOMICINA 500mg/1 U POLVOS PARA RECONSTITUIR INTRAVENOSA (BIOSPIFAR) VIAL 1 U/CAJA X 10"
      },
      {
        "code" : "2M1039561000104",
        "display" : "METOCARBAMOL 750 mg/1 U/PARACETAMOL 350 mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (INCOBRA & JAQUEDOL) TABLETA 1 U/CAJA X 50"
      },
      {
        "code" : "1H1014241005102",
        "display" : "HIDROXICLOROQUINA 200 mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (MALARQUIN) TABLETA 1 U/CAJA X 100"
      },
      {
        "code" : "1L1011091006101",
        "display" : "LOSARTAN 50mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (GIMED & SANTANIL) TABLETA 1 U/CAJA X 5"
      },
      {
        "code" : "1E1023551004100",
        "display" : "EPINEFRINA 0.5000mg/1 ml OTRAS SOLUCIONES INTRAMUSCULAR (FASTJEKT) APLICADOR 0.3000 ml/CAJA X 1"
      },
      {
        "code" : "2M1053291000103",
        "display" : "ACIDO SALICILICO 5g/100 g/MOMETASONA 0.1000g/100 g UNGÜENTO TOPICA (DERMOTILS) TUBO 25 g/CAJA X 1"
      },
      {
        "code" : "1A1052471000102",
        "display" : "ALUMINIO ACETATO 53mg/100 ml LOCION TOPICA (ACID MANTLE N LOCION) FRASCO 400 ml/FRASCO X 1"
      },
      {
        "code" : "2M1063701000100",
        "display" : "METFORMINA 1000mg/1 U/SITAGLIPTINA 50mg/1 U TABLETAS DE LIBERACION MODIFICADA ORAL (ALTUXERINMET) TABLETA 1 U/CAJA X 14"
      },
      {
        "code" : "1D1040001000100",
        "display" : "DICLOFENACO 954.7000mg/100 ml OTRAS SOLUCIONES TOPICA (GIMED&FENACLIDE) ENVASE 60 ml/ENVASE X 1"
      },
      {
        "code" : "2N1012741000100",
        "display" : "NISTATINA 100000UI/100 g/ZINC 200mg/100 g CREMA TOPICA (NISTYN) TUBO 100 g/TUBO X 30"
      },
      {
        "code" : "1D1040091001100",
        "display" : "DESONIDA 0.0500g/100 g OTRAS EMULSIONES TOPICA (DERMOSUPRIL) FRASCO 120 ml/CAJA X 1"
      },
      {
        "code" : "2O1000901000103",
        "display" : "OXICODONA 5mg/1 U/PARACETAMOL 325mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LEGRAND&SENIDOL) TABLETA 1 U/CAJA X 60"
      },
      {
        "code" : "1C1031661000100",
        "display" : "CANNABIDIOL 10000mg/100 ml OTRAS SOLUCIONES ORAL (EPIDIOLEX) FRASCO 100 ml/CAJA X 1"
      },
      {
        "code" : "1T1047891000100",
        "display" : "TIZANIDINA 2mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (SIRDALUD) TABLETA 1 U/CAJA X 15"
      },
      {
        "code" : "1C1031901000102",
        "display" : "CALCIO 5000mg/100 g GRANULOS DE LIBERACION NO MODIFICADA ORAL (CALCITRAL) SOBRE 8 g/CAJA X 60 (NA)"
      },
      {
        "code" : "1T1048791000102",
        "display" : "TRICLOSAN 200mg/100 g POLVOS PARA NO RECONSTITUIR TOPICA (YODORA) FRASCO 90 g/FRASCO X 1"
      },
      {
        "code" : "2O1044521000100",
        "display" : "OXIDO NITROSO 0.5000m3/100 m3/OXIGENO 0.5000m3/100 m3 GAS INHALATORIA NASAL (OXICALM) CILINDRO 0.8000 m3/CILINDRO X 1 (NA)"
      },
      {
        "code" : "2C1053691000101",
        "display" : "ACIDO FOLICO 0.4000mg/1 U/CALCIO 200mg/1 U/COLECALCIFEROL 400UI/1 U/HIERRO 18mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (CALCIBON NATAL) TABLETA 1 U/CAJA X 60"
      },
      {
        "code" : "1R1006791002100",
        "display" : "RANITIDINA 300 mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (LAPROFF) TABLETA 1 U/CAJA X 10"
      },
      {
        "code" : "2D1003651000106",
        "display" : "DEXTROMETORFANO 20mg/1 U/DIFENHIDRAMINA 25mg/1 U/FENILEFRINA 10mg/1 U/IBUPROFENO 400mg/1 U CAPSULAS DE LIBERACION NO MODIFICADA ORAL (NORAVER) CAPSULA 1 U"
      },
      {
        "code" : "2D1014561001100",
        "display" : "DIOSMINA 450mg/1 U/HESPERIDINA 50mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (DAFLON) TABLETA 1 U/CAJA X 30"
      },
      {
        "code" : "1R1016171006107",
        "display" : "ROSUVASTATINA 40mg/1 U TABLETAS DE LIBERACION NO MODIFICADA ORAL (VUSOREX) TABLETA 1 U/CAJA X 56"
      },
      {
        "code" : "1D1002351006102",
        "display" : "DULOXETINA 60mg/1 U CAPSULAS DE LIBERACION MODIFICADA ORAL (MOMENTA FARMACEUTICA) TABLETA 1 U/CAJA X 8"
      }]
    }]
  }
}

```
