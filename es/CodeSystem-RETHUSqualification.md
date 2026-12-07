# CodeSystem: RETHUS Qualification - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: RETHUS Qualification 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: RETHUS Qualification Codes](ValueSet-RETHUSqualificationCodes.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "RETHUSqualification",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/RETHUSqualification",
  "version" : "0.1.0",
  "name" : "RETHUSqualification",
  "title" : "CodeSystem: RETHUS Qualification",
  "status" : "active",
  "experimental" : false,
  "date" : "2024-11-19",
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
  "description" : "Code system for qualification of professional or technical competencies of healthcare practitioners.\r\n\r\n[ES: Sistema de codificación de cualificación de las competencias de los profesionales de salud.]",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "This code system is used as a nomenclature of qualification of professional or technical competencies of healthcare practitioners (taken from Mipres Version 3 - Sispro).\r\n\r\n[ES: Este sistema de codificación se utiliza como nomenclador de cualificación de las competencias de los profesionales de salud (tomado de la versión 3 de Mipres - Sispro).]",
  "copyright" : "MinSalud Colombia, CC-BY-4.0 2006+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 289,
  "concept" : [{
    "code" : "000",
    "display" : "Bacteriología"
  },
  {
    "code" : "001",
    "display" : "Enfermería"
  },
  {
    "code" : "002",
    "display" : "Instrumentación quirúrgica"
  },
  {
    "code" : "003",
    "display" : "Medicina"
  },
  {
    "code" : "004",
    "display" : "Nutrición y dietética"
  },
  {
    "code" : "005",
    "display" : "Odontología"
  },
  {
    "code" : "006",
    "display" : "Optometría"
  },
  {
    "code" : "007",
    "display" : "Salud ocupacional"
  },
  {
    "code" : "008",
    "display" : "Fisioterapia"
  },
  {
    "code" : "009",
    "display" : "Terapia respiratoria"
  },
  {
    "code" : "010",
    "display" : "Fonoaudiología"
  },
  {
    "code" : "011",
    "display" : "Terapia ocupacional"
  },
  {
    "code" : "012",
    "display" : "Técnica profesional en fisioterapia"
  },
  {
    "code" : "013",
    "display" : "Técnica profesional en fonoaudiología"
  },
  {
    "code" : "014",
    "display" : "Tecnología en radiología e imágenes diagnósticas"
  },
  {
    "code" : "015",
    "display" : "Tecnología en terapia del lenguaje"
  },
  {
    "code" : "016",
    "display" : "Tecnología en terapia ocupacional"
  },
  {
    "code" : "017",
    "display" : "Tecnología en terapia respiratoria"
  },
  {
    "code" : "018",
    "display" : "Técnica profesional en atención prehospitalaria"
  },
  {
    "code" : "019",
    "display" : "Técnica profesional en enfermería"
  },
  {
    "code" : "020",
    "display" : "Técnica profesional en salud pública"
  },
  {
    "code" : "021",
    "display" : "Técnica profesional en salud oral"
  },
  {
    "code" : "022",
    "display" : "Técnica profesional en citohistología"
  },
  {
    "code" : "024",
    "display" : "Técnica profesional en salud ocupacional"
  },
  {
    "code" : "025",
    "display" : "Técnica profesional en instrumentación quirúrgica"
  },
  {
    "code" : "027",
    "display" : "Técnico profesional en mecánica dental"
  },
  {
    "code" : "030",
    "display" : "Técnica profesional en radiología e imag diag"
  },
  {
    "code" : "031",
    "display" : "Técnica profesional en saneamiento ambiental"
  },
  {
    "code" : "037",
    "display" : "Tecnología en mecánica dental"
  },
  {
    "code" : "039",
    "display" : "Tecnología en instrumentación quirúrgica"
  },
  {
    "code" : "040",
    "display" : "Tecnología en citohistología"
  },
  {
    "code" : "041",
    "display" : "Tecnología en atención prehospitalaria"
  },
  {
    "code" : "044",
    "display" : "Tecnología en salud ocupacional"
  },
  {
    "code" : "045",
    "display" : "Tecnología en regencia de farmacia"
  },
  {
    "code" : "049",
    "display" : "Auxiliar en enfermería"
  },
  {
    "code" : "050",
    "display" : "Auxiliar en salud pública"
  },
  {
    "code" : "051",
    "display" : "Auxiliar en salud oral"
  },
  {
    "code" : "052",
    "display" : "Auxiliar en servicios farmacéuticos"
  },
  {
    "code" : "053",
    "display" : "Auxiliar administrativo en salud"
  },
  {
    "code" : "054",
    "display" : "Auxiliar de droguería"
  },
  {
    "code" : "055",
    "display" : "Auxiliar de enfermería"
  },
  {
    "code" : "056",
    "display" : "Auxiliar de consultorio odontológico"
  },
  {
    "code" : "057",
    "display" : "Auxiliar de higiene oral"
  },
  {
    "code" : "058",
    "display" : "Promotor de saneamiento ambiental"
  },
  {
    "code" : "059",
    "display" : "Promotor de salud"
  },
  {
    "code" : "060",
    "display" : "Auxiliar de salud familiar y comunitaria"
  },
  {
    "code" : "061",
    "display" : "Auxiliar de gerontología"
  },
  {
    "code" : "062",
    "display" : "Auxiliar de laboratorio clínico"
  },
  {
    "code" : "064",
    "display" : "Auxiliar de radiología e imágenes diagnósticas"
  },
  {
    "code" : "065",
    "display" : "Auxiliar en salud ocupacional"
  },
  {
    "code" : "067",
    "display" : "Auxiliar en urgencias médicas"
  },
  {
    "code" : "068",
    "display" : "Psicología"
  },
  {
    "code" : "070",
    "display" : "Química farmacéutica"
  },
  {
    "code" : "076",
    "display" : "Técnica profesional en regencia de farmacia"
  },
  {
    "code" : "077",
    "display" : "Técnica profesional en terapia ocupacional"
  },
  {
    "code" : "543",
    "display" : "Tecnología en gerontología"
  },
  {
    "code" : "544",
    "display" : "Gerontología"
  },
  {
    "code" : "545",
    "display" : "Técnica profesional en saneamiento básico"
  },
  {
    "code" : "546",
    "display" : "Tecnología en radiodiagnóstico y radioterapia"
  },
  {
    "code" : "999999",
    "display" : "NO APLICA"
  },
  {
    "code" : "A01",
    "display" : "Auxiliar administrativo en salud",
    "definition" : "Auxiliar"
  },
  {
    "code" : "A02",
    "display" : "Auxiliar en enfermería",
    "definition" : "Auxiliar"
  },
  {
    "code" : "A03",
    "display" : "Auxiliar en salud oral",
    "definition" : "Auxiliar"
  },
  {
    "code" : "A04",
    "display" : "Auxiliar en salud publica",
    "definition" : "Auxiliar"
  },
  {
    "code" : "A05",
    "display" : "Auxiliar en servicios farmacéuticos",
    "definition" : "Auxiliar"
  },
  {
    "code" : "D01",
    "display" : "Medicina Nuclear",
    "definition" : "Especialización"
  },
  {
    "code" : "D02",
    "display" : "Patología",
    "definition" : "Especialización"
  },
  {
    "code" : "D0201",
    "display" : "Especialización en Hematopatología",
    "definition" : "Especialización"
  },
  {
    "code" : "D0202",
    "display" : "Dermatopatología",
    "definition" : "Especialización"
  },
  {
    "code" : "D03",
    "display" : "Radiología e Imágenes Diagnósticas",
    "definition" : "Especialización"
  },
  {
    "code" : "D0301",
    "display" : "Imagen Corporal",
    "definition" : "Especialización"
  },
  {
    "code" : "D0302",
    "display" : "Imagenología Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "D0303",
    "display" : "Neuroradiología",
    "definition" : "Especialización"
  },
  {
    "code" : "D0304",
    "display" : "Radiología Intervencionista",
    "definition" : "Especialización"
  },
  {
    "code" : "D0305",
    "display" : "Especialización en Radio Oncologia",
    "definition" : "Especialización"
  },
  {
    "code" : "D0306",
    "display" : "Especialización en Ultrasonido Diagnostico",
    "definition" : "Especialización"
  },
  {
    "code" : "DA01",
    "display" : "DOCTORADO EN CIENCIAS DE LA SALUD",
    "definition" : "Doctorado"
  },
  {
    "code" : "DA99",
    "display" : "Doctorado",
    "definition" : "Doctorado"
  },
  {
    "code" : "E01",
    "display" : "Salud familiar y comunitaria",
    "definition" : "Especialización"
  },
  {
    "code" : "E02",
    "display" : "Salud ocupacional",
    "definition" : "Especialización"
  },
  {
    "code" : "E03",
    "display" : "Enfermería en cuidado a las personas con heridas y ostomías",
    "definition" : "Especialización"
  },
  {
    "code" : "E05",
    "display" : "ESPECIALIZACION EN ENFERMERIA EN CUIDADO CRITICO",
    "definition" : "Especialización"
  },
  {
    "code" : "E06",
    "display" : "ESPECIALIZACION DE ENFERMERÍA CARDIOVASCULAR",
    "definition" : "Especialización"
  },
  {
    "code" : "E07",
    "display" : "Especialización de Enfermería Oncologica",
    "definition" : "Especialización"
  },
  {
    "code" : "M01",
    "display" : "Alergología",
    "definition" : "Especialización"
  },
  {
    "code" : "M0101",
    "display" : "Alergología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M02",
    "display" : "Anestesiología",
    "definition" : "Especialización"
  },
  {
    "code" : "M0201",
    "display" : "Anestesiología Cardiovascular",
    "definition" : "Especialización"
  },
  {
    "code" : "M0202",
    "display" : "Dolor y Cuidados Paliativos",
    "definition" : "Especialización"
  },
  {
    "code" : "M0203",
    "display" : "Especialización en Anestesiologia Pediatrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M03",
    "display" : "Dermatología",
    "definition" : "Especialización"
  },
  {
    "code" : "M0301",
    "display" : "Dermatología Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "M0302",
    "display" : "Dermatología y Cirugia Dermatologica",
    "definition" : "Especialización"
  },
  {
    "code" : "M0303",
    "display" : "Inmunodermatología",
    "definition" : "Especialización"
  },
  {
    "code" : "M0304",
    "display" : "Dermatología pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M04",
    "display" : "Genética Médica",
    "definition" : "Especialización"
  },
  {
    "code" : "M05",
    "display" : "Medicina Aeroespacial",
    "definition" : "Especialización"
  },
  {
    "code" : "M06",
    "display" : "Medicina de Urgencias",
    "definition" : "Especialización"
  },
  {
    "code" : "M07",
    "display" : "Medicina del Deporte",
    "definition" : "Especialización"
  },
  {
    "code" : "M08",
    "display" : "Medicina del dolor y cuidados paliativos",
    "definition" : "Especialización"
  },
  {
    "code" : "M09",
    "display" : "Medicina del Trabajo",
    "definition" : "Especialización"
  },
  {
    "code" : "M10",
    "display" : "Medicina Estética",
    "definition" : "Especialización"
  },
  {
    "code" : "M11",
    "display" : "Medicina Familiar",
    "definition" : "Especialización"
  },
  {
    "code" : "M12",
    "display" : "Medicina Física y Rehabilitación",
    "definition" : "Especialización"
  },
  {
    "code" : "M1201",
    "display" : "Rehabilitación Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1202",
    "display" : "Rehabilitación pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1203",
    "display" : "Especialización en Marcapaso y Electrofisiología Invasiva",
    "definition" : "Especialización"
  },
  {
    "code" : "M13",
    "display" : "Medicina Interna",
    "definition" : "Especialización"
  },
  {
    "code" : "M1301",
    "display" : "Cardiología",
    "definition" : "Especialización"
  },
  {
    "code" : "M130101",
    "display" : "Cardiología Intervencionista y hemodinamia",
    "definition" : "Especialización"
  },
  {
    "code" : "M13010101",
    "display" : "Especialista en Cardiología Intervencionista Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M13010102",
    "display" : "CARDIOLOGIA INTERVENCIONISTA Y HEMODINAMIA PEDIATRICA"
  },
  {
    "code" : "M130102",
    "display" : "Especialización en Electrofisiología Cardiaca",
    "definition" : "Especialización"
  },
  {
    "code" : "M1302",
    "display" : "Cuidados Intensivos",
    "definition" : "Especialización"
  },
  {
    "code" : "M1303",
    "display" : "Endocrinología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1304",
    "display" : "Enfermedades infecciosas",
    "definition" : "Especialización"
  },
  {
    "code" : "M130401",
    "display" : "Especializacion en Microbiologia y Parasitologia",
    "definition" : "Especialización"
  },
  {
    "code" : "M1305",
    "display" : "Gastroenterología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1306",
    "display" : "Geriatría",
    "definition" : "Especialización"
  },
  {
    "code" : "M1307",
    "display" : "Hematología",
    "definition" : "Especialización"
  },
  {
    "code" : "M130701",
    "display" : "Especialización Hematología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1308",
    "display" : "Hematología y Oncología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1309",
    "display" : "Medicina Vascular",
    "definition" : "Especialización"
  },
  {
    "code" : "M1310",
    "display" : "Nefrología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1311",
    "display" : "Neumología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1312",
    "display" : "Oncología",
    "definition" : "Especialización"
  },
  {
    "code" : "M131201",
    "display" : "Especialización en Oncología Radioterápica",
    "definition" : "Especialización"
  },
  {
    "code" : "M131202",
    "display" : "Cirugia Oncologica Pediatrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1313",
    "display" : "Reumatología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1314",
    "display" : "Hepatología",
    "definition" : "Especialización"
  },
  {
    "code" : "M14",
    "display" : "Neurología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1401",
    "display" : "Neurofisiología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1402",
    "display" : "Neurología Oncologica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1403",
    "display" : "EPILEPTOLOGÍA",
    "definition" : "Especialización"
  },
  {
    "code" : "M15",
    "display" : "Pediatría",
    "definition" : "Especialización"
  },
  {
    "code" : "M1501",
    "display" : "Cardiología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1502",
    "display" : "Hematología y Oncología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1503",
    "display" : "Infectología pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1504",
    "display" : "Nefrología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1505",
    "display" : "Neonatología",
    "definition" : "Especialización"
  },
  {
    "code" : "M1506",
    "display" : "Neumología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1507",
    "display" : "Neurología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1508",
    "display" : "Oncología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1509",
    "display" : "Cuidado Intensivo Pediátrico",
    "definition" : "Especialización"
  },
  {
    "code" : "M1510",
    "display" : "Gastroenterología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1511",
    "display" : "Reumatología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1512",
    "display" : "Endocrinología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1513",
    "display" : "ALERGOLOGIA E INMUNOLOGIA CLINICA PEDIATRICA",
    "definition" : "Especialización"
  },
  {
    "code" : "M16",
    "display" : "Psiquiatría",
    "definition" : "Especialización"
  },
  {
    "code" : "M1601",
    "display" : "Psiquiatría de Enlace",
    "definition" : "Especialización"
  },
  {
    "code" : "M1602",
    "display" : "Psiquiatría pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1603",
    "display" : "Psiquiatría geriátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "M1604",
    "display" : "Neuropsiquiatría",
    "definition" : "Especialización"
  },
  {
    "code" : "M17",
    "display" : "Toxicología Clínica",
    "definition" : "Especialización"
  },
  {
    "code" : "M18",
    "display" : "Medicina forense",
    "definition" : "Especialización"
  },
  {
    "code" : "M19",
    "display" : "Radioterapia",
    "definition" : "Especialización"
  },
  {
    "code" : "M20",
    "display" : "Medicina Homeopática",
    "definition" : "Especialización"
  },
  {
    "code" : "M21",
    "display" : "Especialización en Farmacología Clínica",
    "definition" : "Especialización"
  },
  {
    "code" : "MA01",
    "display" : "Maestría en Medicina Alternativa",
    "definition" : "Maestría"
  },
  {
    "code" : "MA09",
    "display" : "MAESTRIA EN SALUD PÚBLICA",
    "definition" : "Maestría"
  },
  {
    "code" : "MA15",
    "display" : "MAESTRÍA EN EPIDEMIOLOGÍA",
    "definition" : "Maestría"
  },
  {
    "code" : "MA20",
    "display" : "MAESTRÍA EN BIOLOGÍA Y CLINICA DEL CANCER",
    "definition" : "Maestría"
  },
  {
    "code" : "MA99",
    "display" : "Maestria",
    "definition" : "Maestría"
  },
  {
    "code" : "OD01",
    "display" : "Ortodoncia y Ortopedia",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0101",
    "display" : "Ortopedia Maxilar",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0102",
    "display" : "Operatoria Dental Estética",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0103",
    "display" : "Maestría en ciencias en enfasis en ortodoncia",
    "definition" : "Maestría"
  },
  {
    "code" : "OD02",
    "display" : "Rehabilitación Oral",
    "definition" : "Especialización"
  },
  {
    "code" : "OD03",
    "display" : "Odontopediatría",
    "definition" : "Especialización"
  },
  {
    "code" : "OD04",
    "display" : "Endodoncia",
    "definition" : "Especialización"
  },
  {
    "code" : "OD05",
    "display" : "Periodoncia",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0501",
    "display" : "Periodoncia e Implantologia Oral",
    "definition" : "Especialización"
  },
  {
    "code" : "OD06",
    "display" : "Cirugía Oral",
    "definition" : "Especialización"
  },
  {
    "code" : "OD07",
    "display" : "Cirugía Maxilofacial",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0701",
    "display" : "Cirugia Oncologica Maxilofacial",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0702",
    "display" : "Cirugía oral y maxilofacial",
    "definition" : "Especialización"
  },
  {
    "code" : "OD08",
    "display" : "Radiología Oral",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0801",
    "display" : "Radiología Dento Maxilofacial",
    "definition" : "Especialización"
  },
  {
    "code" : "OD09",
    "display" : "Estomatologia",
    "definition" : "Especialización"
  },
  {
    "code" : "OD0901",
    "display" : "Estomatologia y Cirugia Oral",
    "definition" : "Especialización"
  },
  {
    "code" : "OD10",
    "display" : "Implantologia Oral y Reconstructiva",
    "definition" : "Especialización"
  },
  {
    "code" : "OD11",
    "display" : "Operatoria Dental Estética",
    "definition" : "Especialización"
  },
  {
    "code" : "OD12",
    "display" : "Odontología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "OD13",
    "display" : "Especialista en protesis maxilofacial",
    "definition" : "Especialización"
  },
  {
    "code" : "OD14",
    "display" : "Especialista en prostodoncia",
    "definition" : "Especialización"
  },
  {
    "code" : "P01",
    "display" : "Bacteriología",
    "definition" : "Universitaria"
  },
  {
    "code" : "P02",
    "display" : "Microbiología y bioanálisis",
    "definition" : "Universitaria"
  },
  {
    "code" : "P03",
    "display" : "Enfermería",
    "definition" : "Universitaria"
  },
  {
    "code" : "P0301",
    "display" : "Perfusion y Circulacion Extracorporea",
    "definition" : "Especialización"
  },
  {
    "code" : "P04",
    "display" : "Fisioterapia",
    "definition" : "Universitaria"
  },
  {
    "code" : "P0401",
    "display" : "Doctora en Fisioterapia",
    "definition" : "Especialización"
  },
  {
    "code" : "P05",
    "display" : "Fonoaudiología",
    "definition" : "Universitaria"
  },
  {
    "code" : "P0501",
    "display" : "Trastorno del Lenguaje y del Habla",
    "definition" : "Especialización"
  },
  {
    "code" : "P06",
    "display" : "Instrumentación quirúrgica",
    "definition" : "Universitaria"
  },
  {
    "code" : "P07",
    "display" : "Medicina",
    "definition" : "Universitaria"
  },
  {
    "code" : "P08",
    "display" : "Nutrición y dietética",
    "definition" : "Universitaria"
  },
  {
    "code" : "P09",
    "display" : "Odontología",
    "definition" : "Universitaria"
  },
  {
    "code" : "P0901",
    "display" : "Doctor en odontología",
    "definition" : "Doctorado"
  },
  {
    "code" : "P10",
    "display" : "Optometría",
    "definition" : "Universitaria"
  },
  {
    "code" : "P11",
    "display" : "Psicología",
    "definition" : "Universitaria"
  },
  {
    "code" : "P12",
    "display" : "Seguridad y salud en el trabajo",
    "definition" : "Universitaria"
  },
  {
    "code" : "P13",
    "display" : "Terapia ocupacional",
    "definition" : "Universitaria"
  },
  {
    "code" : "P14",
    "display" : "Terapia respiratoria",
    "definition" : "Universitaria"
  },
  {
    "code" : "P15",
    "display" : "Terapia psicosocial",
    "definition" : "Universitaria"
  },
  {
    "code" : "P16",
    "display" : "Gerontología",
    "definition" : "Universitaria"
  },
  {
    "code" : "P17",
    "display" : "Química Farmacéutica",
    "definition" : "Universitaria"
  },
  {
    "code" : "P1701",
    "display" : "Doctorado en Bioquímica clinica, nutrición y patología molecular",
    "definition" : "Doctorado"
  },
  {
    "code" : "P1702",
    "display" : "Especialista en Análisis Clínicos",
    "definition" : "Especialización"
  },
  {
    "code" : "P18",
    "display" : "ORTOPTISTA",
    "definition" : "Universitaria"
  },
  {
    "code" : "Q01",
    "display" : "Cirugía General",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0101",
    "display" : "Cirugía Cardiovascular",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0102",
    "display" : "Cirugía de Cabeza y Cuello",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0103",
    "display" : "Cirugía de Mama y tumores de Tejidos Blandos",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0104",
    "display" : "Cirugía de Tórax",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0105",
    "display" : "Cirugía Gastrointestinal",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0106",
    "display" : "Cirugía Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q010601",
    "display" : "Cirugía Oncológica de Cabeza y Cuello",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0107",
    "display" : "Coloproctología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0108",
    "display" : "Cirugía de Trasplantes",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0109",
    "display" : "Cirugía vascular y angiología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0110",
    "display" : "Cirugía vascular periférica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0111",
    "display" : "Cirugía Endoscópica Gastrointestinal",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0112",
    "display" : "Cirugía Cardiovascular Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0113",
    "display" : "Cirugía Laparoscópica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q02",
    "display" : "Cirugía Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q03",
    "display" : "Cirugía Plástica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0301",
    "display" : "Cirugía Plástica Facial",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0302",
    "display" : "Cirugía Plástica Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0303",
    "display" : "Cirugía plástica de mano",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0304",
    "display" : "Cirugía Plástica Reconstructiva y Estética",
    "definition" : "Especialización"
  },
  {
    "code" : "Q030401",
    "display" : "Especialista en Microcirugía General y Reconstructiva",
    "definition" : "Especialización"
  },
  {
    "code" : "Q04",
    "display" : "Ginecología y Obstetricia",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0401",
    "display" : "Ginecología Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0402",
    "display" : "Medicina Materno Fetal",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0403",
    "display" : "Medicina reproductiva",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0404",
    "display" : "Mastología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q05",
    "display" : "Neurocirugía",
    "definition" : "Especialización"
  },
  {
    "code" : "Q06",
    "display" : "Oftalmología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0601",
    "display" : "Oftalmología Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0602",
    "display" : "Oftalmología pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0603",
    "display" : "Retina y vitreo",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0604",
    "display" : "Especializacion en Cornea y Cirugia Refractiva",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0605",
    "display" : "Oculoplastia, Orbita y Via Lagrimal",
    "definition" : "Especialización"
  },
  {
    "code" : "Q07",
    "display" : "Ortopedia y Traumatología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0701",
    "display" : "Cirugía de pie y tobillo",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0702",
    "display" : "Cirugía de Columna",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0703",
    "display" : "Cirugía de cadera y rodilla",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0704",
    "display" : "Cirugía de Mano",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0705",
    "display" : "Ortopedia Infantil",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0706",
    "display" : "Ortopedia Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q08",
    "display" : "Otorrinolaringología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0801",
    "display" : "Laringología y Vía Superior",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0802",
    "display" : "Otología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0803",
    "display" : "Especialización en Cirugía Otológica de Cabeza y Cuello",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0804",
    "display" : "Especialización en Otologia y Otoneurologia",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0805",
    "display" : "Neurotologia",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0806",
    "display" : "ESPECIALISTA EN OTORRINOLARINGOLOGÍA PEDIÁTRICA",
    "definition" : "Especialización"
  },
  {
    "code" : "Q09",
    "display" : "Urología",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0901",
    "display" : "Urología Pediátrica",
    "definition" : "Especialización"
  },
  {
    "code" : "Q0902",
    "display" : "Urología Oncológica",
    "definition" : "Especialización"
  },
  {
    "code" : "T01",
    "display" : "Tecnología  en mecánica dental",
    "definition" : "Tecnología"
  },
  {
    "code" : "T02",
    "display" : "Tecnología en atención prehospitalaria",
    "definition" : "Tecnología"
  },
  {
    "code" : "T03",
    "display" : "Tecnología en citohistología",
    "definition" : "Tecnología"
  },
  {
    "code" : "T04",
    "display" : "Tecnología en desarrollo y adaptación de prótesis y ortesis",
    "definition" : "Tecnología"
  },
  {
    "code" : "T05",
    "display" : "Tecnología en seguridad y salud en el trabajo",
    "definition" : "Tecnología"
  },
  {
    "code" : "T06",
    "display" : "Tecnología en laboratorio de prótesis dental",
    "definition" : "Tecnología"
  },
  {
    "code" : "T07",
    "display" : "Tecnología en laboratorio de rehabilitación dental",
    "definition" : "Tecnología"
  },
  {
    "code" : "T08",
    "display" : "Tecnología en laboratorio dental",
    "definition" : "Tecnología"
  },
  {
    "code" : "T09",
    "display" : "Tecnología en manejo de fuentes abiertas de uso diagnóstico y terapéutico",
    "definition" : "Tecnología"
  },
  {
    "code" : "T10",
    "display" : "Tecnología en mecánica dental",
    "definition" : "Tecnología"
  },
  {
    "code" : "T11",
    "display" : "Tecnología en promoción de la salud",
    "definition" : "Tecnología"
  },
  {
    "code" : "T12",
    "display" : "Tecnología en radiodiagnóstico y radioterapia",
    "definition" : "Tecnología"
  },
  {
    "code" : "T13",
    "display" : "Tecnología en radiología e imágenes diagnósticas",
    "definition" : "Tecnología"
  },
  {
    "code" : "T14",
    "display" : "Tecnología en regencia de farmacia",
    "definition" : "Tecnología"
  },
  {
    "code" : "T15",
    "display" : "Tecnología en sanidad naval",
    "definition" : "Tecnología"
  },
  {
    "code" : "T16",
    "display" : "Tecnología en radioterapia",
    "definition" : "Tecnología"
  },
  {
    "code" : "T17",
    "display" : "Tecnología en Nutrición y Dietética",
    "definition" : "Tecnología"
  },
  {
    "code" : "TC01",
    "display" : "Técnico profesional en atención prehospitalaria",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC02",
    "display" : "Técnico profesional en seguridad y salud en el trabajo",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC03",
    "display" : "Técnico profesional en laboratorio de prótesis dental",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC04",
    "display" : "Técnico profesional en mecánica dental",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC05",
    "display" : "Técnico profesional en saneamiento básico",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC06",
    "display" : "Técnico profesional en tanatopraxia",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC07",
    "display" : "Técnico profesional en citohistología",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC08",
    "display" : "Técnico profesional en salud oral",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC09",
    "display" : "Tecnico Profesional en Terapia Ocupacional",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC10",
    "display" : "Tecnico Profesional en Fisioterapia",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "TC11",
    "display" : "Tecnico Profesional en Laboratorio",
    "definition" : "Técnico profesional"
  },
  {
    "code" : "V04",
    "display" : "ESPECIALIZACIÓN EN SEGURIDAD DEL PACIENTE",
    "definition" : "Especialización"
  }]
}

```
