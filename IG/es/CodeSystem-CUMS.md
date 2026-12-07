# CodeSystem: Unique Medication Codes - Colombia - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Unique Medication Codes - Colombia 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Identificación de medicamentos - Coomeva](ValueSet-medication-codes-coomeva-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "CUMS",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/CUMS",
  "version" : "0.1.0",
  "name" : "CUMS",
  "title" : "CodeSystem: Unique Medication Codes - Colombia",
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
  "description" : "Sistema de codificación de Código Único de Medicamentos en Colombia (CUMS).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de Código Único de Medicamentos en Colombia (CUMS).",
  "copyright" : "MinSalud Colombia, CCBY4.0 2021+",
  "caseSensitive" : true,
  "content" : "fragment",
  "concept" : [{
    "code" : "31330",
    "display" : "MOTRIN® 800 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "32566",
    "display" : "CLAVULIN® 500 MG TABLETAS"
  },
  {
    "code" : "32820",
    "display" : "CLAVULIN® SUSPENSION 250"
  },
  {
    "code" : "36575",
    "display" : "AMOXICILINA CAPSULAS 500 MG"
  },
  {
    "code" : "39114",
    "display" : "NAPROXENO 250 MG TABLETA"
  },
  {
    "code" : "224493",
    "display" : "CLAVULIN® JUNIOR 12 H (POLVO PARA RECONSTITUIR A SUSPENSION ORAL)"
  },
  {
    "code" : "19900510",
    "display" : "MOTRIN® 400 MG"
  },
  {
    "code" : "19904176",
    "display" : "NAPROXENO SODICO 550 MG TABLETA RECUBIERTA"
  },
  {
    "code" : "19909128",
    "display" : "NEOGRAM® TABLETA"
  },
  {
    "code" : "19927831",
    "display" : "NAPROXENO TABLETAS RECUBIERTAS 250 MG"
  },
  {
    "code" : "19934889",
    "display" : "RELADOL® TABLETAS"
  },
  {
    "code" : "19937061",
    "display" : "NORAVER- G CONTRA LOS SINTOMAS DE LA GRIPA"
  },
  {
    "code" : "19944399",
    "display" : "IBUPROFENO TABLETAS 400 MG"
  },
  {
    "code" : "19959398",
    "display" : "CARDIOASPIRINA® 81MG TABLETAS CON CUBIERTA ENTERICA"
  },
  {
    "code" : "19992938",
    "display" : "MOVIDOL®"
  },
  {
    "code" : "20006710",
    "display" : "INFEMOX® CAPSULAS"
  },
  {
    "code" : "20027170",
    "display" : "IBUPROFENO TABLETAS RECUBIERTAS 800 MG"
  },
  {
    "code" : "20028367",
    "display" : "NAPROXENO TABLETAS RECUBIERTAS 500 MG"
  },
  {
    "code" : "20031136",
    "display" : "ALCADOL® ULTRA"
  },
  {
    "code" : "20034334",
    "display" : "AMOXEM ® 500 MG"
  },
  {
    "code" : "20037830",
    "display" : "DURAFEX"
  },
  {
    "code" : "20038756",
    "display" : "SUPRIFENO SUSPENSION ORAL 2 G /100 ML"
  },
  {
    "code" : "20062919",
    "display" : "IBUPIRIÑO®"
  },
  {
    "code" : "20073433",
    "display" : "CONGESTEX FORTE GRIPA"
  },
  {
    "code" : "20079039",
    "display" : "ATAK CLAV®"
  },
  {
    "code" : "20082270",
    "display" : "VENCEDOL®TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20083462",
    "display" : "SOLOMOXY"
  },
  {
    "code" : "20086048",
    "display" : "ATAK BD ® 875 MG TABLETA RECUBIERTA"
  },
  {
    "code" : "20086565",
    "display" : "AMOXICILINA 500 MG CAPSULAS"
  },
  {
    "code" : "20089999",
    "display" : "CEFADOL®"
  },
  {
    "code" : "20091356",
    "display" : "NAPROFEN ® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20095641",
    "display" : "DOLINSTANT® 100 MG/5 ML SUSPENSION ORAL"
  },
  {
    "code" : "20097529",
    "display" : "SPASMOFLEX ®FORTE TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20097707",
    "display" : "LEGRIP PLUS"
  },
  {
    "code" : "20097708",
    "display" : "NEXT GL GENOMMA LAB®"
  },
  {
    "code" : "20099719",
    "display" : "AMOXOLQRP®"
  },
  {
    "code" : "20102583",
    "display" : "AMOXICILINA 250 MG/5 ML POLVO PARA SUSPENSIÓN ORAL"
  },
  {
    "code" : "20104221",
    "display" : "DURAFLEX ADVANCE."
  },
  {
    "code" : "20112370",
    "display" : "FIN-ESPAM FEM ® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20113049",
    "display" : "ZODIPIN®"
  },
  {
    "code" : "20113881",
    "display" : "MIALGILOX"
  },
  {
    "code" : "20114154",
    "display" : "TIOMED® FORTE"
  },
  {
    "code" : "20114842",
    "display" : "METOCARBAMOL 500 MG + IBUPROFENO 200MG."
  },
  {
    "code" : "20115558",
    "display" : "BUFEDOL® F"
  },
  {
    "code" : "20121023",
    "display" : "AMOXCLAVER® 625"
  },
  {
    "code" : "20121189",
    "display" : "AMOXICILINA 400 ACIDO CLAVULANICO 57"
  },
  {
    "code" : "20121277",
    "display" : "VEROXINA ® 250"
  },
  {
    "code" : "20121771",
    "display" : "TRIPSOPEN ® 500 MG CAPSULAS"
  },
  {
    "code" : "20121772",
    "display" : "TRIPSOPEN ® POLVO PARA RECONSTITUIR A SUSPENSION ORAL"
  },
  {
    "code" : "20122253",
    "display" : "AMOXCLAVER® 1000"
  },
  {
    "code" : "20122610",
    "display" : "TRIFAMOX SUSPENSION DUO"
  },
  {
    "code" : "20123891",
    "display" : "GOFEN FORTE®"
  },
  {
    "code" : "20124922",
    "display" : "AMOXCLAVER® 312.5 POLVO PARA SUSPENSION ORAL"
  },
  {
    "code" : "20125150",
    "display" : "AMOXICILINA 250 MG/5 ML POLVO PARA SUSPENSIÓN ORAL"
  },
  {
    "code" : "20125193",
    "display" : "WEIDERMICINA 500 MG CAPSULAS"
  },
  {
    "code" : "20125206",
    "display" : "WEIDERMICINA 250 MG/5 ML POLVO PARA SUSPENSION."
  },
  {
    "code" : "20126847",
    "display" : "DOLIVIUM® PLUS TABLETA RECUBIERTA"
  },
  {
    "code" : "20128919",
    "display" : "DOXU® 7.5"
  },
  {
    "code" : "20129546",
    "display" : "GENFAR DOL ULTRAFORTE"
  },
  {
    "code" : "20129968",
    "display" : "NAPROXENO 500 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20131004",
    "display" : "TREDOL® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20131066",
    "display" : "AMOXICILINA 400 MG + ÁCIDO CLAVULANICO 57 MG / 5 ML POLVO PARA RECONSTITUIR A SUSPENSIÓN ORAL"
  },
  {
    "code" : "20131947",
    "display" : "AKRIMOXYL ®250MG /5ML POLVO PARA SUSPENSION"
  },
  {
    "code" : "20131977",
    "display" : "AMOXICLIN DUO® COMPRIMIDOS RECUBIERTOS"
  },
  {
    "code" : "20133395",
    "display" : "AMOXICILINA 500 MG + ACIDO CLAVULANICO 125 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20133692",
    "display" : "KETONOZ® 400 MG"
  },
  {
    "code" : "20133770",
    "display" : "AMOXICILINA 250MG/5 ML+ ACIDO CLAVULANICO 62.5 MG /5 MLPOLVO PARA RECONSTITUIR A SUSPENSIÓNORAL"
  },
  {
    "code" : "20133790",
    "display" : "AMOXICILINA + CLAVULANATO DE POTASIO 400 + 57 MG / 5 ML POLVO PARA RECONSTIUTIR A SUSPENSIÓN ORAL"
  },
  {
    "code" : "20135836",
    "display" : "AMOXIDAL 1.0 G"
  },
  {
    "code" : "20137563",
    "display" : "AMOXICILINA 875 MG + ÁCIDO CLAVULÓNICO 125 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20138975",
    "display" : "BIOMICILINA® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20143321",
    "display" : "AMOXIDAL PLUS COMPRIMIDOS RECUBIERTOS"
  },
  {
    "code" : "20147326",
    "display" : "MOVIDOL® M"
  },
  {
    "code" : "20147981",
    "display" : "AMOXICLIN DUO® NIÑOS POLVO PARA RECONSTITUIR A SUSPENSIÓN ORAL"
  },
  {
    "code" : "20151834",
    "display" : "ACIX®"
  },
  {
    "code" : "20151888",
    "display" : "BACTROLESS® 500 MG CÁPSULAS"
  },
  {
    "code" : "20153910",
    "display" : "IBYRAF ®"
  },
  {
    "code" : "20155039",
    "display" : "DORALIV MIGRA®"
  },
  {
    "code" : "20155743",
    "display" : "IBUPROFENO 4MG/ ML"
  },
  {
    "code" : "20155967",
    "display" : "SANADOL ADVANCED"
  },
  {
    "code" : "20156034",
    "display" : "SUPRIM-D"
  },
  {
    "code" : "20156147",
    "display" : "DORALIV® 400 MG"
  },
  {
    "code" : "20156373",
    "display" : "REDUGRIP®"
  },
  {
    "code" : "20158779",
    "display" : "AMOXIDAL 250MG/5ML"
  },
  {
    "code" : "20159060",
    "display" : "AMOXIDAL® 500 MG/5ML"
  },
  {
    "code" : "20161817",
    "display" : "FOLTRIP ®"
  },
  {
    "code" : "20163771",
    "display" : "AMOXICILINA 875 MG+ ACIDO CLAVULANICO 125 MGTABLETA"
  },
  {
    "code" : "20164988",
    "display" : "CEFABLAN®"
  },
  {
    "code" : "20168494",
    "display" : "ALFACILINA® 250MG/5ML"
  },
  {
    "code" : "20169707",
    "display" : "AMOXICILINA 875MG"
  },
  {
    "code" : "20171458",
    "display" : "KOACT 642.9"
  },
  {
    "code" : "20176040",
    "display" : "GIMEDOL EXTRA FUERTE"
  },
  {
    "code" : "20177646",
    "display" : "NEXAID® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20179712",
    "display" : "ACTRON MAX ®CÁPSULA BLANDA"
  },
  {
    "code" : "20187915",
    "display" : "APRODOL FORTE ®"
  },
  {
    "code" : "20188646",
    "display" : "AMPLIEX® 250 MG/5 ML."
  },
  {
    "code" : "20188767",
    "display" : "KALMADOL CHILDREN®SUSPENSION ORAL"
  },
  {
    "code" : "20191816",
    "display" : "NODOL SPAS®"
  },
  {
    "code" : "20192258",
    "display" : "AMOKEM CV® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20195411",
    "display" : "VENCEDOL® FEMME 400MG CAPSULA DURA CON CONTENIDO LIQUIDO"
  },
  {
    "code" : "20196545",
    "display" : "SIMDOLL FEM® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20198689",
    "display" : "DELTMOXI CÁPSULAS 500MG"
  },
  {
    "code" : "20199242",
    "display" : "AMOXICILINA POLVO PARA SUSPENSION ORAL 250MG/5 ML"
  },
  {
    "code" : "20201899",
    "display" : "ALINAX UP®"
  },
  {
    "code" : "20204579",
    "display" : "IPICLAV® SUSPENSION 457"
  },
  {
    "code" : "20205291",
    "display" : "NAPROXENO SODICO 275 MG"
  },
  {
    "code" : "20206619",
    "display" : "DOLOCODONA"
  },
  {
    "code" : "20206821",
    "display" : "IBUPROFENO 800 MG TABLETA RECUBIERTA"
  },
  {
    "code" : "20207756",
    "display" : "IBUPROFENO 400 MG TABLETA RECUBIERTA"
  },
  {
    "code" : "20208299",
    "display" : "AMOXICLADELT® TABLETAS 625 MG"
  },
  {
    "code" : "20208953",
    "display" : "IBUPROFENO 600 MG CAPSULA BLANDA"
  },
  {
    "code" : "20210473",
    "display" : "RELAFEN® TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20210883",
    "display" : "DOLUMBAR® FORTE"
  },
  {
    "code" : "20211792",
    "display" : "BLOCDOL BX 500 MG."
  },
  {
    "code" : "20216035",
    "display" : "AMOXICILINA 875MG TABLETA"
  },
  {
    "code" : "20219403",
    "display" : "ORTOFLEX ® L TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20223411",
    "display" : "AMOXICILINA 500 MG CÁPSULAS"
  },
  {
    "code" : "20225690",
    "display" : "NOTTS DORALIV NIÑOS"
  },
  {
    "code" : "20230828",
    "display" : "AMOXICILINA 250 MG + ACIDO CLAVULÁNICO 62.5 MG / 5ML POLVO PARA RECONSTITUIR A SUSPENSIÓN ORAL"
  },
  {
    "code" : "20230842",
    "display" : "AMOXICILINA 500 MG + ACIDO CLAVULÁNICO 125 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20230859",
    "display" : "AMOXICILINA 875 MG + ACIDO CLAVULÁNICO 125 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20232977",
    "display" : "NAPROXENO 500 MG TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20233344",
    "display" : "AINEDAP® FORTE"
  },
  {
    "code" : "20258062",
    "display" : "AFLIXDOL® FORTE TABLETAS"
  },
  {
    "code" : "20137789",
    "display" : "CODALGEN®"
  },
  {
    "code" : "20087738",
    "display" : "DOLOFF® 7.5-325 TABLETAS RECUBIERTAS."
  },
  {
    "code" : "20138422",
    "display" : "CODALGEN® F"
  },
  {
    "code" : "20190946",
    "display" : "ACETAMINOFÉN 325 MG + FOSFATO DE CODEÍNA 30 MG TABLETAS"
  },
  {
    "code" : "20110089",
    "display" : "PYCDOL 325/8 MG"
  },
  {
    "code" : "20190532",
    "display" : "NODOL MAX® TABLETA RECUBIERTA"
  },
  {
    "code" : "20113513",
    "display" : "DEPALGOS® 5 MG /325 MG"
  },
  {
    "code" : "20152354",
    "display" : "ACUVICTA®"
  },
  {
    "code" : "20218626",
    "display" : "TRAMYDOL® COMPUESTO TABLETAS RECUBIERTAS"
  },
  {
    "code" : "20155033",
    "display" : "FIREXIFEN JARABE"
  },
  {
    "code" : "20172805",
    "display" : "GENIOL NIÑOS 3% JARABE"
  },
  {
    "code" : "20176507",
    "display" : "DOLONAL®"
  },
  {
    "code" : "35595",
    "display" : "AMETREX JARABE"
  },
  {
    "code" : "20149123",
    "display" : "ALGISIL® 500 MG SOFTGEL"
  },
  {
    "code" : "20114189",
    "display" : "ACETAMINOFEN RAPID GEL"
  },
  {
    "code" : "46000",
    "display" : "DOLOFEN® 500 MG."
  },
  {
    "code" : "20229168",
    "display" : "ADOREM® BABY 3.2 G / 100 ML JARABE"
  },
  {
    "code" : "20146942",
    "display" : "OCTALGINA 1% SOLUCIÓN INYECTABLE - ACETAMINOFÉN 1% SOLUCIÓN INYECTABLE"
  },
  {
    "code" : "20179253",
    "display" : "LESPYREN®"
  },
  {
    "code" : "20145940",
    "display" : "MEJORAL® TABLETA RECUBIERTA"
  },
  {
    "code" : "20152244",
    "display" : "ACERADOX®"
  },
  {
    "code" : "20154863",
    "display" : "GENIOL®500MG"
  },
  {
    "code" : "20168474",
    "display" : "PRODOL® MTABLETAS"
  },
  {
    "code" : "20156693",
    "display" : "PUNZADOL®"
  },
  {
    "code" : "20176946",
    "display" : "FIREXIFEN® 500 MG"
  },
  {
    "code" : "19986458",
    "display" : "ACETAMINOFEN TABLETAS 500 MG"
  },
  {
    "code" : "20126339",
    "display" : "ACETAMINOFEN GOTAS"
  },
  {
    "code" : "20147590",
    "display" : "CATALAC® GOTAS ORALES 100 MG/ML"
  },
  {
    "code" : "20155035",
    "display" : "FIREXIFEN GOTAS"
  },
  {
    "code" : "20164285",
    "display" : "DOLEX NIÑOS GOTAS (SOLUCIÓN)"
  },
  {
    "code" : "20093114",
    "display" : "SANAFEN® GOTAS 100 MG/ML"
  },
  {
    "code" : "207412",
    "display" : "ACETAMINOFEN GOTAS"
  },
  {
    "code" : "20164279",
    "display" : "DOLEX BEBES JARABE"
  },
  {
    "code" : "20164282",
    "display" : "DOLEX NIÑOS 3.2% JARABE"
  },
  {
    "code" : "20122539",
    "display" : "ACETAMINOFEN 32 MG/ML"
  },
  {
    "code" : "20162754",
    "display" : "LOFOTEN® JARABE"
  },
  {
    "code" : "20147594",
    "display" : "CATALAC® 250 MG / 5 ML SUSPENSION"
  },
  {
    "code" : "20160239",
    "display" : "ALGISIL® 250 MG/ 5 ML . SUSPENSION"
  },
  {
    "code" : "20172807",
    "display" : "GENIOL NIÑOS SUSPENSIÓN250MG / 5ML"
  },
  {
    "code" : "207411",
    "display" : "ACETAMINOFEN JARABE"
  },
  {
    "code" : "20036840",
    "display" : "SANAFEN ® JARABE"
  },
  {
    "code" : "20071759",
    "display" : "DOLEX® FORTE NF"
  },
  {
    "code" : "20120374",
    "display" : "NORAVER® NF NOCHE"
  },
  {
    "code" : "20115063",
    "display" : "BALANDOF® 7.5 - 325"
  },
  {
    "code" : "20131730",
    "display" : "SINALGEN FORTE® 7.5/325 TABLETAS"
  },
  {
    "code" : "20102177",
    "display" : "VICK® FORT-9"
  },
  {
    "code" : "20120371",
    "display" : "NORAVER® NF DIA"
  },
  {
    "code" : "20152795",
    "display" : "PARAGRIP CAPSULAS"
  },
  {
    "code" : "20168487",
    "display" : "GENIOL® GRIPA"
  },
  {
    "code" : "20175112",
    "display" : "ULTRAGRIP® CAPSULAS"
  },
  {
    "code" : "20194943",
    "display" : "EFRIMEL® SOLUCION ORAL"
  },
  {
    "code" : "20188459",
    "display" : "RESFRYGRYP NOCHE®"
  },
  {
    "code" : "20195443",
    "display" : "DOLICOX GRIP®NOCHE"
  },
  {
    "code" : "20019621",
    "display" : "OXYGRIP® JARABE"
  }]
}

```
