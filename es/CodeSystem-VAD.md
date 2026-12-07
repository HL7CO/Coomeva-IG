# CodeSystem: Vía de Administración de Dosis (VAD) - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Vía de Administración de Dosis (VAD) 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: Mipres Dosage Route](ValueSet-VADCodigos.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "VAD",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/VAD",
  "version" : "0.1.0",
  "name" : "VAD",
  "title" : "CodeSystem: Vía de Administración de Dosis (VAD)",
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
  "description" : "Sistema de codificación de vía de administración de dosis de un medicamento (VAD).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de vía de administración de dosis de un medicamento  (VAD)",
  "copyright" : "SISPRO, CCBY4.0 2006+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 119,
  "concept" : [{
    "code" : "001",
    "display" : "AURICULAR (OTICA)"
  },
  {
    "code" : "002",
    "display" : "BUCAL"
  },
  {
    "code" : "003",
    "display" : "CUTANEA"
  },
  {
    "code" : "004",
    "display" : "DENTAL"
  },
  {
    "code" : "005",
    "display" : "ENDOCERVICAL"
  },
  {
    "code" : "006",
    "display" : "ENDOSINUSIAL"
  },
  {
    "code" : "007",
    "display" : "ENDOTRAQUEAL"
  },
  {
    "code" : "008",
    "display" : "EPIDURAL"
  },
  {
    "code" : "009",
    "display" : "EXTRA-AMNIOTICO"
  },
  {
    "code" : "010",
    "display" : "VIA A TRAVES DE HEMODIALISIS"
  },
  {
    "code" : "011",
    "display" : "INTRA CORPUS CAVERNOSO"
  },
  {
    "code" : "012",
    "display" : "INTRAAMNIOTICA"
  },
  {
    "code" : "013",
    "display" : "INTRAARTERIAL"
  },
  {
    "code" : "014",
    "display" : "INTRAARTICULAR"
  },
  {
    "code" : "015",
    "display" : "INTRAUTERINA"
  },
  {
    "code" : "016",
    "display" : "INTRACARDIACA"
  },
  {
    "code" : "017",
    "display" : "INTRACAVERNOSA"
  },
  {
    "code" : "018",
    "display" : "INTRACEREBRAL"
  },
  {
    "code" : "019",
    "display" : "INTRACERVICAL"
  },
  {
    "code" : "020",
    "display" : "INTRACISTERNAL (CEREBELOMEDULAR)"
  },
  {
    "code" : "021",
    "display" : "INTRACORNEAL"
  },
  {
    "code" : "022",
    "display" : "INTRACORONARIA"
  },
  {
    "code" : "023",
    "display" : "INTRADERMICA"
  },
  {
    "code" : "024",
    "display" : "INTRADISCAL"
  },
  {
    "code" : "025",
    "display" : "INTRAHEPATICA"
  },
  {
    "code" : "026",
    "display" : "USO INTRALESIONAL"
  },
  {
    "code" : "027",
    "display" : "USO INTRALINFATICO"
  },
  {
    "code" : "028",
    "display" : "INTRAMEDULAR"
  },
  {
    "code" : "029",
    "display" : "INTRAMENINGEA"
  },
  {
    "code" : "030",
    "display" : "INTRAMUSCULAR"
  },
  {
    "code" : "031",
    "display" : "INTRAOCULAR"
  },
  {
    "code" : "032",
    "display" : "INTRAPERICARDIAL"
  },
  {
    "code" : "033",
    "display" : "INTRAPERITONEAL"
  },
  {
    "code" : "034",
    "display" : "INTRAPLEURAL"
  },
  {
    "code" : "035",
    "display" : "INTRASINOVIAL"
  },
  {
    "code" : "036",
    "display" : "INTRATECAL"
  },
  {
    "code" : "037",
    "display" : "INTRATORAXICA"
  },
  {
    "code" : "038",
    "display" : "INTRATRAQUEAL"
  },
  {
    "code" : "039",
    "display" : "INTRATUMORAL"
  },
  {
    "code" : "040",
    "display" : "BOLO INTRAVENOSO"
  },
  {
    "code" : "041",
    "display" : "GOTEO INTRAVENOSO"
  },
  {
    "code" : "042",
    "display" : "INTRAVENOSA"
  },
  {
    "code" : "043",
    "display" : "INTRAVESICAL"
  },
  {
    "code" : "044",
    "display" : "IONTOFORESIS"
  },
  {
    "code" : "045",
    "display" : "NASAL"
  },
  {
    "code" : "046",
    "display" : "TECNICA DE VENDAJE OCLUSIVO"
  },
  {
    "code" : "047",
    "display" : "OFTALMICA"
  },
  {
    "code" : "048",
    "display" : "ORAL"
  },
  {
    "code" : "049",
    "display" : "OROFARINGEA"
  },
  {
    "code" : "050",
    "display" : "OTRA"
  },
  {
    "code" : "051",
    "display" : "PARENTERAL*"
  },
  {
    "code" : "052",
    "display" : "PERIARTICULAR"
  },
  {
    "code" : "053",
    "display" : "PERINEURAL"
  },
  {
    "code" : "054",
    "display" : "RECTAL"
  },
  {
    "code" : "055",
    "display" : "INHALATORIA"
  },
  {
    "code" : "056",
    "display" : "RETROBULBAL"
  },
  {
    "code" : "057",
    "display" : "SUBCONJUNTIVAL"
  },
  {
    "code" : "058",
    "display" : "SUBCUTANEA"
  },
  {
    "code" : "060",
    "display" : "SUBLINGUAL"
  },
  {
    "code" : "061",
    "display" : "TOPICA"
  },
  {
    "code" : "062",
    "display" : "TRANSDERMICA"
  },
  {
    "code" : "063",
    "display" : "TRANSMAMARIA"
  },
  {
    "code" : "064",
    "display" : "TRANSPLACENTARIA"
  },
  {
    "code" : "066",
    "display" : "URETRAL"
  },
  {
    "code" : "067",
    "display" : "VAGINAL"
  },
  {
    "code" : "068",
    "display" : "CONJUNTIVAL"
  },
  {
    "code" : "069",
    "display" : "ELECTRO-OSMOSIS"
  },
  {
    "code" : "070",
    "display" : "ENTERAL"
  },
  {
    "code" : "071",
    "display" : "GASTROENTERAL"
  },
  {
    "code" : "072",
    "display" : "INTRAGINGIVAL"
  },
  {
    "code" : "075",
    "display" : "IN VITRO"
  },
  {
    "code" : "076",
    "display" : "INFILTRACION"
  },
  {
    "code" : "077",
    "display" : "INTERSTICIAL"
  },
  {
    "code" : "078",
    "display" : "INTRABDOMINAL"
  },
  {
    "code" : "079",
    "display" : "INTRABILIAR"
  },
  {
    "code" : "080",
    "display" : "INTRABRONQUIAL"
  },
  {
    "code" : "081",
    "display" : "INTRABURSAL"
  },
  {
    "code" : "082",
    "display" : "INTRACARTILAGINOSO"
  },
  {
    "code" : "083",
    "display" : "INTRACAUDAL"
  },
  {
    "code" : "084",
    "display" : "INTRACAVITARIA"
  },
  {
    "code" : "085",
    "display" : "INTRACORONARIO, DENTAL"
  },
  {
    "code" : "086",
    "display" : "INTRADUCTAL"
  },
  {
    "code" : "087",
    "display" : "INTRADUODENAL"
  },
  {
    "code" : "088",
    "display" : "INTRADURAL"
  },
  {
    "code" : "089",
    "display" : "INTRAEPIDERMAL"
  },
  {
    "code" : "090",
    "display" : "INTRAESOFAGICA"
  },
  {
    "code" : "091",
    "display" : "INTRAGASTRICA"
  },
  {
    "code" : "092",
    "display" : "INTRAILEAL"
  },
  {
    "code" : "093",
    "display" : "INTRAOVARICA"
  },
  {
    "code" : "094",
    "display" : "INTRAPROSTATICA"
  },
  {
    "code" : "095",
    "display" : "INTRAPULMONAR"
  },
  {
    "code" : "096",
    "display" : "INTRASINUSAL (SENOSPARANASALES)"
  },
  {
    "code" : "097",
    "display" : "INTRAESTERNAL"
  },
  {
    "code" : "098",
    "display" : "INTRATENDINOSA"
  },
  {
    "code" : "099",
    "display" : "INTRATESTICULAR"
  },
  {
    "code" : "100",
    "display" : "INTRATUBULAR"
  },
  {
    "code" : "101",
    "display" : "INTRATIMPANICA"
  },
  {
    "code" : "102",
    "display" : "INTRAVASCULAR"
  },
  {
    "code" : "103",
    "display" : "INTRAVENTRICULAR"
  },
  {
    "code" : "104",
    "display" : "INTRAVITREA"
  },
  {
    "code" : "105",
    "display" : "IRRIGACION"
  },
  {
    "code" : "106",
    "display" : "LARINGEO"
  },
  {
    "code" : "107",
    "display" : "LARINGOFARINGEAL"
  },
  {
    "code" : "108",
    "display" : "SONDA NASOGASTRICA"
  },
  {
    "code" : "110",
    "display" : "USO OROMUCOSA"
  },
  {
    "code" : "111",
    "display" : "PERCUTANEA"
  },
  {
    "code" : "112",
    "display" : "PERIDURAL"
  },
  {
    "code" : "113",
    "display" : "PERIODONTAL"
  },
  {
    "code" : "114",
    "display" : "TEJIDO BLANDO"
  },
  {
    "code" : "115",
    "display" : "SUBARACNOIDEA"
  },
  {
    "code" : "116",
    "display" : "SUBMUCOSA"
  },
  {
    "code" : "117",
    "display" : "TRANSMUCOSA"
  },
  {
    "code" : "118",
    "display" : "TRANSTRAQUEAL"
  },
  {
    "code" : "119",
    "display" : "TRANSTIMPANICA"
  },
  {
    "code" : "120",
    "display" : "URETERAL"
  },
  {
    "code" : "500",
    "display" : "INTRADETRUSOR"
  },
  {
    "code" : "501",
    "display" : "USO EPILESIONAL"
  },
  {
    "code" : "502",
    "display" : "INHALATORIA NASAL"
  },
  {
    "code" : "503",
    "display" : "INHALATORIA BUCAL"
  }]
}

```
