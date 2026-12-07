# CodeSystem: Codification of the Political-Administrative Division of Colombia (Divipola) - Guía de Implementación Coomeva v0.1.0

## CodeSystem: CodeSystem: Codification of the Political-Administrative Division of Colombia (Divipola) 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [ValueSet: DIVIPOLA Departments](ValueSet-DIVIPOLAdepartments.md)
* [ValueSet: DIVIPOLA Municipalities](ValueSet-DIVIPOLAmunicipalities.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "DIVIPOLA",
  "language" : "es",
  "url" : "https://fhir.minsalud.gov.co/rda/CodeSystem/DIVIPOLA",
  "version" : "0.1.0",
  "name" : "DIVIPOLA",
  "title" : "CodeSystem: Codification of the Political-Administrative Division of Colombia (Divipola)",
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
  "description" : "La División Político Administrativa de Colombia - DIVIPOLA Es una nomenclatura estandarizada, diseñada por el DANE para la identificación de Entidades Territoriales (departamentos, distritos y municipios), Áreas No Municipalizadas y Centros Poblados, mediante la asignación de un código numérico único a cada una de estas unidades territoriales.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CO",
      "display" : "Colombia"
    }]
  }],
  "purpose" : "Este sistema de codificación se utiliza como nomenclador de entidades territoriales dentro de la jurisdicción de Colombia, utilizado en las *Extensiones FHIR* asociadas con el tipo de dato *Address*.",
  "copyright" : "DANE, CC-BY-4.0 1967+",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 1154,
  "concept" : [{
    "code" : "05",
    "display" : "ANTIOQUIA",
    "concept" : [{
      "code" : "05001",
      "display" : "MEDELLÍN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,257590259, Longitude: -75,61103107)"
    },
    {
      "code" : "05002",
      "display" : "ABEJORRAL",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,803728154, Longitude: -75,43847353)"
    },
    {
      "code" : "05004",
      "display" : "ABRIAQUÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,627569378, Longitude: -76,08597756)"
    },
    {
      "code" : "05021",
      "display" : "ALEJANDRÍA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,365534125, Longitude: -75,09059702)"
    },
    {
      "code" : "05030",
      "display" : "AMAGÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,032921994, Longitude: -75,7080031)"
    },
    {
      "code" : "05031",
      "display" : "AMALFI",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,977788843, Longitude: -74,9812393)"
    },
    {
      "code" : "05034",
      "display" : "ANDES",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,604993248, Longitude: -75,94128391)"
    },
    {
      "code" : "05036",
      "display" : "ANGELÓPOLIS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,121430303, Longitude: -75,71594966)"
    },
    {
      "code" : "05038",
      "display" : "ANGOSTURA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,861498764, Longitude: -75,358316)"
    },
    {
      "code" : "05040",
      "display" : "ANORÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,193110778, Longitude: -75,10848954)"
    },
    {
      "code" : "05042",
      "display" : "SANTA FÉ DE ANTIOQUIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,535711576, Longitude: -75,90426658)"
    },
    {
      "code" : "05044",
      "display" : "ANZÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,293546613, Longitude: -75,91736927)"
    },
    {
      "code" : "05045",
      "display" : "APARTADÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,86047815, Longitude: -76,58236264)"
    },
    {
      "code" : "05051",
      "display" : "ARBOLETES",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 8,611395262, Longitude: -76,41478317)"
    },
    {
      "code" : "05055",
      "display" : "ARGELIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,708114524, Longitude: -75,09469795)"
    },
    {
      "code" : "05059",
      "display" : "ARMENIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,163683758, Longitude: -75,80995528)"
    },
    {
      "code" : "05079",
      "display" : "BARBOSA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,443417935, Longitude: -75,32924085)"
    },
    {
      "code" : "05086",
      "display" : "BELMIRA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,665853953, Longitude: -75,68621659)"
    },
    {
      "code" : "05088",
      "display" : "BELLO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,358841086, Longitude: -75,58973588)"
    },
    {
      "code" : "05091",
      "display" : "BETANIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,727081285, Longitude: -75,98689107)"
    },
    {
      "code" : "05093",
      "display" : "BETULIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,185783612, Longitude: -75,95649246)"
    },
    {
      "code" : "05101",
      "display" : "CIUDAD BOLÍVAR",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,840995666, Longitude: -76,01065253)"
    },
    {
      "code" : "05107",
      "display" : "BRICEÑO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,111788462, Longitude: -75,56223474)"
    },
    {
      "code" : "05113",
      "display" : "BURITICÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,80906489, Longitude: -75,91206595)"
    },
    {
      "code" : "05120",
      "display" : "CÁCERES",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,665155105, Longitude: -75,22369744)"
    },
    {
      "code" : "05125",
      "display" : "CAICEDO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,423463639, Longitude: -75,99351498)"
    },
    {
      "code" : "05129",
      "display" : "CALDAS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,054446841, Longitude: -75,62642674)"
    },
    {
      "code" : "05134",
      "display" : "CAMPAMENTO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,036017478, Longitude: -75,28766178)"
    },
    {
      "code" : "05138",
      "display" : "CAÑASGORDAS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,814950023, Longitude: -76,02689632)"
    },
    {
      "code" : "05142",
      "display" : "CARACOLÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,33797388, Longitude: -74,73354817)"
    },
    {
      "code" : "05145",
      "display" : "CARAMANTA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,555275296, Longitude: -75,63082096)"
    },
    {
      "code" : "05147",
      "display" : "CAREPA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,757967437, Longitude: -76,64374657)"
    },
    {
      "code" : "05148",
      "display" : "EL CARMEN DE VIBORAL",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,978078841, Longitude: -75,2635361)"
    },
    {
      "code" : "05150",
      "display" : "CAROLINA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,754821442, Longitude: -75,30590654)"
    },
    {
      "code" : "05154",
      "display" : "CAUCASIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,867941792, Longitude: -75,03501824)"
    },
    {
      "code" : "05172",
      "display" : "CHIGORODÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,631665644, Longitude: -76,63964213)"
    },
    {
      "code" : "05190",
      "display" : "CISNEROS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,550065431, Longitude: -75,08254116)"
    },
    {
      "code" : "05197",
      "display" : "COCORNÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,005593074, Longitude: -75,16015403)"
    },
    {
      "code" : "05206",
      "display" : "CONCEPCIÓN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,376106187, Longitude: -75,21785901)"
    },
    {
      "code" : "05209",
      "display" : "CONCORDIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,057468678, Longitude: -75,90014678)"
    },
    {
      "code" : "05212",
      "display" : "COPACABANA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,351882893, Longitude: -75,50075633)"
    },
    {
      "code" : "05234",
      "display" : "DABEIBA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,992243782, Longitude: -76,31426328)"
    },
    {
      "code" : "05237",
      "display" : "DONMATÍAS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,492403905, Longitude: -75,42227687)"
    },
    {
      "code" : "05240",
      "display" : "EBÉJICO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,326444922, Longitude: -75,78331175)"
    },
    {
      "code" : "05250",
      "display" : "EL BAGRE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,704633351, Longitude: -74,66427726)"
    },
    {
      "code" : "05264",
      "display" : "ENTRERRÍOS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,594656004, Longitude: -75,55913083)"
    },
    {
      "code" : "05266",
      "display" : "ENVIGADO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,154394922, Longitude: -75,54686779)"
    },
    {
      "code" : "05282",
      "display" : "FREDONIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,887702934, Longitude: -75,67926242)"
    },
    {
      "code" : "05284",
      "display" : "FRONTINO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,691364773, Longitude: -76,33199656)"
    },
    {
      "code" : "05306",
      "display" : "GIRALDO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,663095863, Longitude: -75,94804663)"
    },
    {
      "code" : "05308",
      "display" : "GIRARDOTA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,379745895, Longitude: -75,44795744)"
    },
    {
      "code" : "05310",
      "display" : "GÓMEZ PLATA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,709562839, Longitude: -75,19270291)"
    },
    {
      "code" : "05313",
      "display" : "GRANADA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,123380721, Longitude: -75,12763646)"
    },
    {
      "code" : "05315",
      "display" : "GUADALUPE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,861576325, Longitude: -75,22591303)"
    },
    {
      "code" : "05318",
      "display" : "GUARNE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,266625703, Longitude: -75,43730801)"
    },
    {
      "code" : "05321",
      "display" : "GUATAPÉ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,236329826, Longitude: -75,15651272)"
    },
    {
      "code" : "05347",
      "display" : "HELICONIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,214511788, Longitude: -75,74971002)"
    },
    {
      "code" : "05353",
      "display" : "HISPANIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,797039002, Longitude: -75,90669203)"
    },
    {
      "code" : "05360",
      "display" : "ITAGÜÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,179279438, Longitude: -75,6142037)"
    },
    {
      "code" : "05361",
      "display" : "ITUANGO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,341549718, Longitude: -75,67842277)"
    },
    {
      "code" : "05364",
      "display" : "JARDÍN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,574444339, Longitude: -75,81842575)"
    },
    {
      "code" : "05368",
      "display" : "JERICÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,769820536, Longitude: -75,76488256)"
    },
    {
      "code" : "05376",
      "display" : "LA CEJA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,992524843, Longitude: -75,43086935)"
    },
    {
      "code" : "05380",
      "display" : "LA ESTRELLA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,137595883, Longitude: -75,64895499)"
    },
    {
      "code" : "05390",
      "display" : "LA PINTADA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,746583958, Longitude: -75,60220206)"
    },
    {
      "code" : "05400",
      "display" : "LA UNIÓN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,940434685, Longitude: -75,35429023)"
    },
    {
      "code" : "05411",
      "display" : "LIBORINA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,723990935, Longitude: -75,78300046)"
    },
    {
      "code" : "05425",
      "display" : "MACEO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,534573585, Longitude: -74,71410854)"
    },
    {
      "code" : "05440",
      "display" : "MARINILLA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,18520515, Longitude: -75,30487933)"
    },
    {
      "code" : "05467",
      "display" : "MONTEBELLO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,916853903, Longitude: -75,51972693)"
    },
    {
      "code" : "05475",
      "display" : "MURINDÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,828773855, Longitude: -76,70861349)"
    },
    {
      "code" : "05480",
      "display" : "MUTATÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,329557848, Longitude: -76,4630657)"
    },
    {
      "code" : "05483",
      "display" : "NARIÑO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,581275312, Longitude: -75,19457019)"
    },
    {
      "code" : "05490",
      "display" : "NECOCLÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 8,493728551, Longitude: -76,67699588)"
    },
    {
      "code" : "05495",
      "display" : "NECHÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,983477394, Longitude: -74,65844186)"
    },
    {
      "code" : "05501",
      "display" : "OLAYA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,611418083, Longitude: -75,77567097)"
    },
    {
      "code" : "05541",
      "display" : "PEÑOL",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,232396368, Longitude: -75,22350906)"
    },
    {
      "code" : "05543",
      "display" : "PEQUE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,044180058, Longitude: -75,88968843)"
    },
    {
      "code" : "05576",
      "display" : "PUEBLORRICO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,80970186, Longitude: -75,86076667)"
    },
    {
      "code" : "05579",
      "display" : "PUERTO BERRÍO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,481922267, Longitude: -74,5287421)"
    },
    {
      "code" : "05585",
      "display" : "PUERTO NARE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,126539139, Longitude: -74,70317722)"
    },
    {
      "code" : "05591",
      "display" : "PUERTO TRIUNFO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,954830151, Longitude: -74,6861918)"
    },
    {
      "code" : "05604",
      "display" : "REMEDIOS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,997267375, Longitude: -74,55865652)"
    },
    {
      "code" : "05607",
      "display" : "RETIRO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,053444254, Longitude: -75,51573805)"
    },
    {
      "code" : "05615",
      "display" : "RIONEGRO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,150785807, Longitude: -75,41076052)"
    },
    {
      "code" : "05628",
      "display" : "SABANALARGA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,901000506, Longitude: -75,79222754)"
    },
    {
      "code" : "05631",
      "display" : "SABANETA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,138305183, Longitude: -75,60880599)"
    },
    {
      "code" : "05642",
      "display" : "SALGAR",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,970502334, Longitude: -75,98137251)"
    },
    {
      "code" : "05647",
      "display" : "SAN ANDRÉS DE CUERQUÍA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,918427233, Longitude: -75,6657758)"
    },
    {
      "code" : "05649",
      "display" : "SAN CARLOS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,193789659, Longitude: -74,90732769)"
    },
    {
      "code" : "05652",
      "display" : "SAN FRANCISCO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,840093731, Longitude: -74,98176334)"
    },
    {
      "code" : "05656",
      "display" : "SAN JERÓNIMO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,438300409, Longitude: -75,70310727)"
    },
    {
      "code" : "05658",
      "display" : "SAN JOSÉ DE LA MONTAÑA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,823258913, Longitude: -75,67770826)"
    },
    {
      "code" : "05659",
      "display" : "SAN JUAN DE URABÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 8,707141583, Longitude: -76,53248234)"
    },
    {
      "code" : "05660",
      "display" : "SAN LUIS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,024205956, Longitude: -75,0076674)"
    },
    {
      "code" : "05664",
      "display" : "SAN PEDRO DE LOS MILAGROS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,458666308, Longitude: -75,5624839)"
    },
    {
      "code" : "05665",
      "display" : "SAN PEDRO DE URABÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 8,37915695, Longitude: -76,31664233)"
    },
    {
      "code" : "05667",
      "display" : "SAN RAFAEL",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,31074453, Longitude: -74,99858652)"
    },
    {
      "code" : "05670",
      "display" : "SAN ROQUE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,466165211, Longitude: -74,9450732)"
    },
    {
      "code" : "05674",
      "display" : "SAN VICENTE FERRER",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,310387522, Longitude: -75,32740163)"
    },
    {
      "code" : "05679",
      "display" : "SANTA BÁRBARA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,878984956, Longitude: -75,58330371)"
    },
    {
      "code" : "05686",
      "display" : "SANTA ROSA DE OSOS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,675827825, Longitude: -75,43814333)"
    },
    {
      "code" : "05690",
      "display" : "SANTO DOMINGO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,481044132, Longitude: -75,14260097)"
    },
    {
      "code" : "05697",
      "display" : "EL SANTUARIO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,124209495, Longitude: -75,25212278)"
    },
    {
      "code" : "05736",
      "display" : "SEGOVIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,26692339, Longitude: -74,62163926)"
    },
    {
      "code" : "05756",
      "display" : "SONSÓN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,826388779, Longitude: -74,83637623)"
    },
    {
      "code" : "05761",
      "display" : "SOPETRÁN",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,520164552, Longitude: -75,74580903)"
    },
    {
      "code" : "05789",
      "display" : "TÁMESIS",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,673758571, Longitude: -75,70979974)"
    },
    {
      "code" : "05790",
      "display" : "TARAZÁ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,488875998, Longitude: -75,40189438)"
    },
    {
      "code" : "05792",
      "display" : "TARSO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,871064557, Longitude: -75,82871144)"
    },
    {
      "code" : "05809",
      "display" : "TITIRIBÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,058349971, Longitude: -75,79966005)"
    },
    {
      "code" : "05819",
      "display" : "TOLEDO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,016397069, Longitude: -75,71363382)"
    },
    {
      "code" : "05837",
      "display" : "TURBO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 8,173851745, Longitude: -76,5740377)"
    },
    {
      "code" : "05842",
      "display" : "URAMITA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,913916924, Longitude: -76,13318514)"
    },
    {
      "code" : "05847",
      "display" : "URRAO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,33534134, Longitude: -76,25906482)"
    },
    {
      "code" : "05854",
      "display" : "VALDIVIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,265404213, Longitude: -75,40094502)"
    },
    {
      "code" : "05856",
      "display" : "VALPARAÍSO",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,651937802, Longitude: -75,63083412)"
    },
    {
      "code" : "05858",
      "display" : "VEGACHÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,836535122, Longitude: -74,7540302)"
    },
    {
      "code" : "05861",
      "display" : "VENECIA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 5,956576355, Longitude: -75,77722423)"
    },
    {
      "code" : "05873",
      "display" : "VIGÍA DEL FUERTE",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,453351334, Longitude: -76,69504802)"
    },
    {
      "code" : "05885",
      "display" : "YALÍ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,716870679, Longitude: -74,75565002)"
    },
    {
      "code" : "05887",
      "display" : "YARUMAL",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,9881309, Longitude: -75,45439957)"
    },
    {
      "code" : "05890",
      "display" : "YOLOMBÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,64442786, Longitude: -75,02990266)"
    },
    {
      "code" : "05893",
      "display" : "YONDÓ",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 6,925159318, Longitude: -74,15824041)"
    },
    {
      "code" : "05895",
      "display" : "ZARAGOZA",
      "definition" : "Municipality of ANTIOQUIA, (Latitude: 7,474004006, Longitude: -74,85848326)"
    }]
  },
  {
    "code" : "08",
    "display" : "ATLÁNTICO",
    "concept" : [{
      "code" : "08001",
      "display" : "BARRANQUILLA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,98152051, Longitude: -74,82771544)"
    },
    {
      "code" : "08078",
      "display" : "BARANOA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,79329302, Longitude: -74,92219491)"
    },
    {
      "code" : "08137",
      "display" : "CAMPO DE LA CRUZ",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,38405079, Longitude: -74,88466039)"
    },
    {
      "code" : "08141",
      "display" : "CANDELARIA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,48902047, Longitude: -74,87756627)"
    },
    {
      "code" : "08296",
      "display" : "GALAPA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,89771991, Longitude: -74,88708788)"
    },
    {
      "code" : "08372",
      "display" : "JUAN DE ACOSTA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,82306503, Longitude: -75,07841904)"
    },
    {
      "code" : "08421",
      "display" : "LURUACO",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,63503116, Longitude: -75,15402741)"
    },
    {
      "code" : "08433",
      "display" : "MALAMBO",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,84828864, Longitude: -74,80617555)"
    },
    {
      "code" : "08436",
      "display" : "MANATÍ",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,45414555, Longitude: -74,98477367)"
    },
    {
      "code" : "08520",
      "display" : "PALMAR DE VARELA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,69481208, Longitude: -74,7701509)"
    },
    {
      "code" : "08549",
      "display" : "PIOJÓ",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,74078959, Longitude: -75,14366034)"
    },
    {
      "code" : "08558",
      "display" : "POLONUEVO",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,76740141, Longitude: -74,85414844)"
    },
    {
      "code" : "08560",
      "display" : "PONEDERA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,59465102, Longitude: -74,79847316)"
    },
    {
      "code" : "08573",
      "display" : "PUERTO COLOMBIA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 11,0044226, Longitude: -74,9074058)"
    },
    {
      "code" : "08606",
      "display" : "REPELÓN",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,50757051, Longitude: -75,12188053)"
    },
    {
      "code" : "08634",
      "display" : "SABANAGRANDE",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,79894015, Longitude: -74,7687966)"
    },
    {
      "code" : "08638",
      "display" : "SABANALARGA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,62250777, Longitude: -74,95510542)"
    },
    {
      "code" : "08675",
      "display" : "SANTA LUCÍA",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,35364192, Longitude: -74,96541179)"
    },
    {
      "code" : "08685",
      "display" : "SANTO TOMÁS",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,75562656, Longitude: -74,78726468)"
    },
    {
      "code" : "08758",
      "display" : "SOLEDAD",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,9069066, Longitude: -74,7784249)"
    },
    {
      "code" : "08770",
      "display" : "SUAN",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,31085035, Longitude: -74,90713308)"
    },
    {
      "code" : "08832",
      "display" : "TUBARÁ",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,90721938, Longitude: -74,98423293)"
    },
    {
      "code" : "08849",
      "display" : "USIACURÍ",
      "definition" : "Municipality of ATLÁNTICO, (Latitude: 10,74052266, Longitude: -74,98267413)"
    }]
  },
  {
    "code" : "11",
    "display" : "BOGOTÁ, D.C.",
    "concept" : [{
      "code" : "11001",
      "display" : "BOGOTÁ, D.C.",
      "definition" : "Municipality of BOGOTÁ, D.C., (Latitude: 4,316107698, Longitude: -74,1810727)"
    }]
  },
  {
    "code" : "13",
    "display" : "BOLÍVAR",
    "concept" : [{
      "code" : "13001",
      "display" : "CARTAGENA DE INDIAS",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,46343362, Longitude: -75,45889915)"
    },
    {
      "code" : "13006",
      "display" : "ACHÍ",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,622943262, Longitude: -74,47805945)"
    },
    {
      "code" : "13030",
      "display" : "ALTOS DEL ROSARIO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,757468863, Longitude: -74,19515811)"
    },
    {
      "code" : "13042",
      "display" : "ARENAL",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,362996158, Longitude: -74,10301905)"
    },
    {
      "code" : "13052",
      "display" : "ARJONA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,16422123, Longitude: -75,37121788)"
    },
    {
      "code" : "13062",
      "display" : "ARROYOHONDO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,24171805, Longitude: -75,02690422)"
    },
    {
      "code" : "13074",
      "display" : "BARRANCO DE LOBA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,837077654, Longitude: -74,27966531)"
    },
    {
      "code" : "13140",
      "display" : "CALAMAR",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,15517098, Longitude: -74,99995949)"
    },
    {
      "code" : "13160",
      "display" : "CANTAGALLO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 7,239229146, Longitude: -74,10014043)"
    },
    {
      "code" : "13188",
      "display" : "CICUCO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,235268598, Longitude: -74,68840962)"
    },
    {
      "code" : "13212",
      "display" : "CÓRDOBA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,540047515, Longitude: -74,89445635)"
    },
    {
      "code" : "13222",
      "display" : "CLEMENCIA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,55663696, Longitude: -75,31446653)"
    },
    {
      "code" : "13244",
      "display" : "EL CARMEN DE BOLÍVAR",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,699819876, Longitude: -75,15793573)"
    },
    {
      "code" : "13248",
      "display" : "EL GUAMO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,03483672, Longitude: -74,92811072)"
    },
    {
      "code" : "13268",
      "display" : "EL PEÑÓN",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,864818786, Longitude: -73,91230147)"
    },
    {
      "code" : "13300",
      "display" : "HATILLO DE LOBA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,981717133, Longitude: -74,09071902)"
    },
    {
      "code" : "13430",
      "display" : "MAGANGUÉ",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,053135895, Longitude: -74,70539318)"
    },
    {
      "code" : "13433",
      "display" : "MAHATES",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,17821391, Longitude: -75,17978161)"
    },
    {
      "code" : "13440",
      "display" : "MARGARITA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,054601889, Longitude: -74,22584706)"
    },
    {
      "code" : "13442",
      "display" : "MARÍA LA BAJA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,976017168, Longitude: -75,34380265)"
    },
    {
      "code" : "13458",
      "display" : "MONTECRISTO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,01710024, Longitude: -74,46342911)"
    },
    {
      "code" : "13468",
      "display" : "SANTA CRUZ DE MOMPOX",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,142512064, Longitude: -74,54519906)"
    },
    {
      "code" : "13473",
      "display" : "MORALES",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,253700061, Longitude: -73,9713459)"
    },
    {
      "code" : "13490",
      "display" : "NOROSÍ",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,50613476, Longitude: -74,11588912)"
    },
    {
      "code" : "13549",
      "display" : "PINILLOS",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,886315511, Longitude: -74,40888476)"
    },
    {
      "code" : "13580",
      "display" : "REGIDOR",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,672628558, Longitude: -73,91450679)"
    },
    {
      "code" : "13600",
      "display" : "RÍO VIEJO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,559982465, Longitude: -73,90298668)"
    },
    {
      "code" : "13620",
      "display" : "SAN CRISTÓBAL",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,36972087, Longitude: -75,07333835)"
    },
    {
      "code" : "13647",
      "display" : "SAN ESTANISLAO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,36468192, Longitude: -75,20523487)"
    },
    {
      "code" : "13650",
      "display" : "SAN FERNANDO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,081483143, Longitude: -74,37186647)"
    },
    {
      "code" : "13654",
      "display" : "SAN JACINTO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,835362011, Longitude: -75,10609201)"
    },
    {
      "code" : "13655",
      "display" : "SAN JACINTO DEL CAUCA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,212463202, Longitude: -74,75082)"
    },
    {
      "code" : "13657",
      "display" : "SAN JUAN NEPOMUCENO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,967957823, Longitude: -75,06571959)"
    },
    {
      "code" : "13667",
      "display" : "SAN MARTÍN DE LOBA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,816088444, Longitude: -74,00599967)"
    },
    {
      "code" : "13670",
      "display" : "SAN PABLO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 7,507922612, Longitude: -74,10356977)"
    },
    {
      "code" : "13673",
      "display" : "SANTA CATALINA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,64981278, Longitude: -75,26548463)"
    },
    {
      "code" : "13683",
      "display" : "SANTA ROSA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,46920726, Longitude: -75,36116053)"
    },
    {
      "code" : "13688",
      "display" : "SANTA ROSA DEL SUR",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 7,772519173, Longitude: -74,26272843)"
    },
    {
      "code" : "13744",
      "display" : "SIMITÍ",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 7,851315534, Longitude: -73,98371609)"
    },
    {
      "code" : "13760",
      "display" : "SOPLAVIENTO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,33209031, Longitude: -75,11699226)"
    },
    {
      "code" : "13780",
      "display" : "TALAIGUA NUEVO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,269516705, Longitude: -74,58695233)"
    },
    {
      "code" : "13810",
      "display" : "TIQUISIO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 8,492345176, Longitude: -74,29676139)"
    },
    {
      "code" : "13836",
      "display" : "TURBACO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,35310756, Longitude: -75,37971541)"
    },
    {
      "code" : "13838",
      "display" : "TURBANA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,25276929, Longitude: -75,43270299)"
    },
    {
      "code" : "13873",
      "display" : "VILLANUEVA",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 10,4449132, Longitude: -75,26736275)"
    },
    {
      "code" : "13894",
      "display" : "ZAMBRANO",
      "definition" : "Municipality of BOLÍVAR, (Latitude: 9,745147021, Longitude: -74,88067037)"
    }]
  },
  {
    "code" : "15",
    "display" : "BOYACÁ",
    "concept" : [{
      "code" : "15001",
      "display" : "TUNJA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,518472615, Longitude: -73,37801856)"
    },
    {
      "code" : "15022",
      "display" : "ALMEIDA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,954825081, Longitude: -73,38813425)"
    },
    {
      "code" : "15047",
      "display" : "AQUITANIA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,437416373, Longitude: -72,87149471)"
    },
    {
      "code" : "15051",
      "display" : "ARCABUCO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,73526424, Longitude: -73,42793109)"
    },
    {
      "code" : "15087",
      "display" : "BELÉN",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,005059265, Longitude: -72,89369887)"
    },
    {
      "code" : "15090",
      "display" : "BERBEO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,230936356, Longitude: -73,12731944)"
    },
    {
      "code" : "15092",
      "display" : "BETÉITIVA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,920858933, Longitude: -72,84857876)"
    },
    {
      "code" : "15097",
      "display" : "BOAVITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,337515626, Longitude: -72,62021239)"
    },
    {
      "code" : "15104",
      "display" : "BOYACÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,439856216, Longitude: -73,38136994)"
    },
    {
      "code" : "15106",
      "display" : "BRICEÑO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,673229265, Longitude: -73,92660705)"
    },
    {
      "code" : "15109",
      "display" : "BUENAVISTA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,489399419, Longitude: -73,95066255)"
    },
    {
      "code" : "15114",
      "display" : "BUSBANZÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,843483731, Longitude: -72,87574623)"
    },
    {
      "code" : "15131",
      "display" : "CALDAS",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,575990669, Longitude: -73,88057508)"
    },
    {
      "code" : "15135",
      "display" : "CAMPOHERMOSO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,006862536, Longitude: -73,1446703)"
    },
    {
      "code" : "15162",
      "display" : "CERINZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,962013698, Longitude: -72,96447288)"
    },
    {
      "code" : "15172",
      "display" : "CHINAVITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,202971639, Longitude: -73,34048074)"
    },
    {
      "code" : "15176",
      "display" : "CHIQUINQUIRÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,622488024, Longitude: -73,80424531)"
    },
    {
      "code" : "15180",
      "display" : "CHISCAS",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,68911806, Longitude: -72,41795675)"
    },
    {
      "code" : "15183",
      "display" : "CHITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,091468485, Longitude: -72,43903174)"
    },
    {
      "code" : "15185",
      "display" : "CHITARAQUE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,984394625, Longitude: -73,42582375)"
    },
    {
      "code" : "15187",
      "display" : "CHIVATÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,556830465, Longitude: -73,26061715)"
    },
    {
      "code" : "15189",
      "display" : "CIÉNEGA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,393059633, Longitude: -73,28205772)"
    },
    {
      "code" : "15204",
      "display" : "CÓMBITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,667822366, Longitude: -73,32137049)"
    },
    {
      "code" : "15212",
      "display" : "COPER",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,452461072, Longitude: -74,05996578)"
    },
    {
      "code" : "15215",
      "display" : "CORRALES",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,82454582, Longitude: -72,84544845)"
    },
    {
      "code" : "15218",
      "display" : "COVARACHÍA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,519521476, Longitude: -72,74020421)"
    },
    {
      "code" : "15223",
      "display" : "CUBARÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,886954878, Longitude: -72,18156285)"
    },
    {
      "code" : "15224",
      "display" : "CUCAITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,527104109, Longitude: -73,44598646)"
    },
    {
      "code" : "15226",
      "display" : "CUÍTIVA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,58775449, Longitude: -72,93953686)"
    },
    {
      "code" : "15232",
      "display" : "CHÍQUIZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,643075648, Longitude: -73,44562391)"
    },
    {
      "code" : "15236",
      "display" : "CHIVOR",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,871181606, Longitude: -73,36142379)"
    },
    {
      "code" : "15238",
      "display" : "DUITAMA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,890602515, Longitude: -73,06709484)"
    },
    {
      "code" : "15244",
      "display" : "EL COCUY",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,353363177, Longitude: -72,41923752)"
    },
    {
      "code" : "15248",
      "display" : "EL ESPINO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,508240556, Longitude: -72,48049625)"
    },
    {
      "code" : "15272",
      "display" : "FIRAVITOBA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,67367659, Longitude: -73,01983352)"
    },
    {
      "code" : "15276",
      "display" : "FLORESTA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,85899211, Longitude: -72,92499827)"
    },
    {
      "code" : "15293",
      "display" : "GACHANTIVÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,744105975, Longitude: -73,5426552)"
    },
    {
      "code" : "15296",
      "display" : "GÁMEZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,799050256, Longitude: -72,72964765)"
    },
    {
      "code" : "15299",
      "display" : "GARAGOA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,089466651, Longitude: -73,31430272)"
    },
    {
      "code" : "15317",
      "display" : "GUACAMAYAS",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,445438546, Longitude: -72,51635332)"
    },
    {
      "code" : "15322",
      "display" : "GUATEQUE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,01450831, Longitude: -73,48812352)"
    },
    {
      "code" : "15325",
      "display" : "GUAYATÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,931424341, Longitude: -73,49663372)"
    },
    {
      "code" : "15332",
      "display" : "GÜICÁN DE LA SIERRA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,566991765, Longitude: -72,25599334)"
    },
    {
      "code" : "15362",
      "display" : "IZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,617366016, Longitude: -72,96986504)"
    },
    {
      "code" : "15367",
      "display" : "JENESANO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,38916272, Longitude: -73,40087021)"
    },
    {
      "code" : "15368",
      "display" : "JERICÓ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,155633662, Longitude: -72,58523093)"
    },
    {
      "code" : "15377",
      "display" : "LABRANZAGRANDE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,541378132, Longitude: -72,5903846)"
    },
    {
      "code" : "15380",
      "display" : "LA CAPILLA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,113167102, Longitude: -73,45923708)"
    },
    {
      "code" : "15401",
      "display" : "LA VICTORIA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,507008121, Longitude: -74,24162727)"
    },
    {
      "code" : "15403",
      "display" : "LA UVITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,265126191, Longitude: -72,55551085)"
    },
    {
      "code" : "15407",
      "display" : "VILLA DE LEYVA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,665762424, Longitude: -73,514948)"
    },
    {
      "code" : "15425",
      "display" : "MACANAL",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,980176495, Longitude: -73,29413695)"
    },
    {
      "code" : "15442",
      "display" : "MARIPÍ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,569810633, Longitude: -74,02003127)"
    },
    {
      "code" : "15455",
      "display" : "MIRAFLORES",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,150953297, Longitude: -73,17896722)"
    },
    {
      "code" : "15464",
      "display" : "MONGUA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,710937981, Longitude: -72,63402875)"
    },
    {
      "code" : "15466",
      "display" : "MONGUÍ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,697352228, Longitude: -72,83298664)"
    },
    {
      "code" : "15469",
      "display" : "MONIQUIRÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,863370485, Longitude: -73,55852538)"
    },
    {
      "code" : "15476",
      "display" : "MOTAVITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,606192449, Longitude: -73,37734267)"
    },
    {
      "code" : "15480",
      "display" : "MUZO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,539429272, Longitude: -74,11177139)"
    },
    {
      "code" : "15491",
      "display" : "NOBSA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,778759851, Longitude: -72,93268324)"
    },
    {
      "code" : "15494",
      "display" : "NUEVO COLÓN",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,354701485, Longitude: -73,44873424)"
    },
    {
      "code" : "15500",
      "display" : "OICATÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,610787844, Longitude: -73,27991905)"
    },
    {
      "code" : "15507",
      "display" : "OTANCHE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,753787787, Longitude: -74,19719423)"
    },
    {
      "code" : "15511",
      "display" : "PACHAVITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,148323877, Longitude: -73,39951219)"
    },
    {
      "code" : "15514",
      "display" : "PÁEZ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,095211035, Longitude: -73,00435863)"
    },
    {
      "code" : "15516",
      "display" : "PAIPA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,762027786, Longitude: -73,13777442)"
    },
    {
      "code" : "15518",
      "display" : "PAJARITO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,382328949, Longitude: -72,69672674)"
    },
    {
      "code" : "15522",
      "display" : "PANQUEBA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,443299758, Longitude: -72,46182431)"
    },
    {
      "code" : "15531",
      "display" : "PAUNA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,688801559, Longitude: -74,00504122)"
    },
    {
      "code" : "15533",
      "display" : "PAYA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,621242742, Longitude: -72,3692906)"
    },
    {
      "code" : "15537",
      "display" : "PAZ DE RÍO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,030008561, Longitude: -72,75988018)"
    },
    {
      "code" : "15542",
      "display" : "PESCA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,498483324, Longitude: -73,07837993)"
    },
    {
      "code" : "15550",
      "display" : "PISBA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,768131812, Longitude: -72,43993232)"
    },
    {
      "code" : "15572",
      "display" : "PUERTO BOYACÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,953466654, Longitude: -74,4528581)"
    },
    {
      "code" : "15580",
      "display" : "QUÍPAMA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,595729831, Longitude: -74,26857067)"
    },
    {
      "code" : "15599",
      "display" : "RAMIRIQUÍ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,319934092, Longitude: -73,310779)"
    },
    {
      "code" : "15600",
      "display" : "RÁQUIRA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,496268621, Longitude: -73,62894438)"
    },
    {
      "code" : "15621",
      "display" : "RONDÓN",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,379947879, Longitude: -73,19650995)"
    },
    {
      "code" : "15632",
      "display" : "SABOYÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,699926051, Longitude: -73,74799466)"
    },
    {
      "code" : "15638",
      "display" : "SÁCHICA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,573464882, Longitude: -73,543102)"
    },
    {
      "code" : "15646",
      "display" : "SAMACÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,47053997, Longitude: -73,5211756)"
    },
    {
      "code" : "15660",
      "display" : "SAN EDUARDO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,234614686, Longitude: -73,04914067)"
    },
    {
      "code" : "15664",
      "display" : "SAN JOSÉ DE PARE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,994154088, Longitude: -73,54386522)"
    },
    {
      "code" : "15667",
      "display" : "SAN LUIS DE GACENO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,798203543, Longitude: -73,13397018)"
    },
    {
      "code" : "15673",
      "display" : "SAN MATEO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,395388812, Longitude: -72,55184862)"
    },
    {
      "code" : "15676",
      "display" : "SAN MIGUEL DE SEMA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,532326922, Longitude: -73,74715898)"
    },
    {
      "code" : "15681",
      "display" : "SAN PABLO DE BORBUR",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,677345066, Longitude: -74,11403749)"
    },
    {
      "code" : "15686",
      "display" : "SANTANA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,057614971, Longitude: -73,48974828)"
    },
    {
      "code" : "15690",
      "display" : "SANTA MARÍA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,823002556, Longitude: -73,25377506)"
    },
    {
      "code" : "15693",
      "display" : "SANTA ROSA DE VITERBO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,892950301, Longitude: -72,9917278)"
    },
    {
      "code" : "15696",
      "display" : "SANTA SOFÍA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,731602716, Longitude: -73,60366287)"
    },
    {
      "code" : "15720",
      "display" : "SATIVANORTE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,13211793, Longitude: -72,73032415)"
    },
    {
      "code" : "15723",
      "display" : "SATIVASUR",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,083405978, Longitude: -72,72410815)"
    },
    {
      "code" : "15740",
      "display" : "SIACHOQUE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,498747701, Longitude: -73,21681778)"
    },
    {
      "code" : "15753",
      "display" : "SOATÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,323088045, Longitude: -72,69604089)"
    },
    {
      "code" : "15755",
      "display" : "SOCOTÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,906513772, Longitude: -72,53646361)"
    },
    {
      "code" : "15757",
      "display" : "SOCHA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,960498836, Longitude: -72,68239784)"
    },
    {
      "code" : "15759",
      "display" : "SOGAMOSO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,646672053, Longitude: -72,8709565)"
    },
    {
      "code" : "15761",
      "display" : "SOMONDOCO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 4,970974064, Longitude: -73,42878785)"
    },
    {
      "code" : "15762",
      "display" : "SORA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,580573191, Longitude: -73,44371838)"
    },
    {
      "code" : "15763",
      "display" : "SOTAQUIRÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,763010553, Longitude: -73,24352232)"
    },
    {
      "code" : "15764",
      "display" : "SORACÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,494890461, Longitude: -73,31899997)"
    },
    {
      "code" : "15774",
      "display" : "SUSACÓN",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,215200578, Longitude: -72,71575634)"
    },
    {
      "code" : "15776",
      "display" : "SUTAMARCHÁN",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,640030759, Longitude: -73,62598773)"
    },
    {
      "code" : "15778",
      "display" : "SUTATENZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,030711335, Longitude: -73,41224401)"
    },
    {
      "code" : "15790",
      "display" : "TASCO",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,882294313, Longitude: -72,72626817)"
    },
    {
      "code" : "15798",
      "display" : "TENZA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,071413139, Longitude: -73,42479699)"
    },
    {
      "code" : "15804",
      "display" : "TIBANÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,301116649, Longitude: -73,3932521)"
    },
    {
      "code" : "15806",
      "display" : "TIBASOSA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,747329389, Longitude: -73,01114724)"
    },
    {
      "code" : "15808",
      "display" : "TINJACÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,577566497, Longitude: -73,67614572)"
    },
    {
      "code" : "15810",
      "display" : "TIPACOQUE",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,42035349, Longitude: -72,69463583)"
    },
    {
      "code" : "15814",
      "display" : "TOCA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,580254287, Longitude: -73,1606969)"
    },
    {
      "code" : "15816",
      "display" : "TOGÜÍ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,921830062, Longitude: -73,48921806)"
    },
    {
      "code" : "15820",
      "display" : "TÓPAGA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,765350303, Longitude: -72,83672958)"
    },
    {
      "code" : "15822",
      "display" : "TOTA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,501297215, Longitude: -72,99633297)"
    },
    {
      "code" : "15832",
      "display" : "TUNUNGUÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,720301516, Longitude: -73,94330927)"
    },
    {
      "code" : "15835",
      "display" : "TURMEQUÉ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,305697418, Longitude: -73,50908714)"
    },
    {
      "code" : "15837",
      "display" : "TUTA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,678126998, Longitude: -73,17343053)"
    },
    {
      "code" : "15839",
      "display" : "TUTAZÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 6,078051903, Longitude: -72,85707832)"
    },
    {
      "code" : "15842",
      "display" : "ÚMBITA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,217241368, Longitude: -73,46338477)"
    },
    {
      "code" : "15861",
      "display" : "VENTAQUEMADA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,383385481, Longitude: -73,52097942)"
    },
    {
      "code" : "15879",
      "display" : "VIRACACHÁ",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,440558216, Longitude: -73,26627456)"
    },
    {
      "code" : "15897",
      "display" : "ZETAQUIRA",
      "definition" : "Municipality of BOYACÁ, (Latitude: 5,285635983, Longitude: -73,16763091)"
    }]
  },
  {
    "code" : "17",
    "display" : "CALDAS",
    "concept" : [{
      "code" : "17001",
      "display" : "MANIZALES",
      "definition" : "Municipality of CALDAS, (Latitude: 5,08343301, Longitude: -75,50727881)"
    },
    {
      "code" : "17013",
      "display" : "AGUADAS",
      "definition" : "Municipality of CALDAS, (Latitude: 5,616204006, Longitude: -75,4554471)"
    },
    {
      "code" : "17042",
      "display" : "ANSERMA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,20029922, Longitude: -75,75289078)"
    },
    {
      "code" : "17050",
      "display" : "ARANZAZU",
      "definition" : "Municipality of CALDAS, (Latitude: 5,265539969, Longitude: -75,47392619)"
    },
    {
      "code" : "17088",
      "display" : "BELALCÁZAR",
      "definition" : "Municipality of CALDAS, (Latitude: 4,99467728, Longitude: -75,81225989)"
    },
    {
      "code" : "17174",
      "display" : "CHINCHINÁ",
      "definition" : "Municipality of CALDAS, (Latitude: 4,974340569, Longitude: -75,65954686)"
    },
    {
      "code" : "17272",
      "display" : "FILADELFIA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,285743777, Longitude: -75,58978784)"
    },
    {
      "code" : "17380",
      "display" : "LA DORADA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,410515691, Longitude: -74,72114262)"
    },
    {
      "code" : "17388",
      "display" : "LA MERCED",
      "definition" : "Municipality of CALDAS, (Latitude: 5,393185716, Longitude: -75,55791071)"
    },
    {
      "code" : "17433",
      "display" : "MANZANARES",
      "definition" : "Municipality of CALDAS, (Latitude: 5,23295391, Longitude: -75,15263447)"
    },
    {
      "code" : "17442",
      "display" : "MARMATO",
      "definition" : "Municipality of CALDAS, (Latitude: 5,492632029, Longitude: -75,60209955)"
    },
    {
      "code" : "17444",
      "display" : "MARQUETALIA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,309142491, Longitude: -75,04117892)"
    },
    {
      "code" : "17446",
      "display" : "MARULANDA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,235585244, Longitude: -75,28316648)"
    },
    {
      "code" : "17486",
      "display" : "NEIRA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,183358589, Longitude: -75,50692977)"
    },
    {
      "code" : "17495",
      "display" : "NORCASIA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,638062349, Longitude: -74,85492707)"
    },
    {
      "code" : "17513",
      "display" : "PÁCORA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,500035035, Longitude: -75,48245057)"
    },
    {
      "code" : "17524",
      "display" : "PALESTINA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,050342543, Longitude: -75,66176266)"
    },
    {
      "code" : "17541",
      "display" : "PENSILVANIA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,407187836, Longitude: -75,16683996)"
    },
    {
      "code" : "17614",
      "display" : "RIOSUCIO",
      "definition" : "Municipality of CALDAS, (Latitude: 5,442275418, Longitude: -75,75220499)"
    },
    {
      "code" : "17616",
      "display" : "RISARALDA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,097563816, Longitude: -75,73335166)"
    },
    {
      "code" : "17653",
      "display" : "SALAMINA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,370332425, Longitude: -75,40962177)"
    },
    {
      "code" : "17662",
      "display" : "SAMANÁ",
      "definition" : "Municipality of CALDAS, (Latitude: 5,519692873, Longitude: -74,99718577)"
    },
    {
      "code" : "17665",
      "display" : "SAN JOSÉ",
      "definition" : "Municipality of CALDAS, (Latitude: 5,083424513, Longitude: -75,8101789)"
    },
    {
      "code" : "17777",
      "display" : "SUPÍA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,45295802, Longitude: -75,64035705)"
    },
    {
      "code" : "17867",
      "display" : "VICTORIA",
      "definition" : "Municipality of CALDAS, (Latitude: 5,447542859, Longitude: -74,83622502)"
    },
    {
      "code" : "17873",
      "display" : "VILLAMARÍA",
      "definition" : "Municipality of CALDAS, (Latitude: 4,940211591, Longitude: -75,43544014)"
    },
    {
      "code" : "17877",
      "display" : "VITERBO",
      "definition" : "Municipality of CALDAS, (Latitude: 5,047822054, Longitude: -75,879297)"
    }]
  },
  {
    "code" : "18",
    "display" : "CAQUETÁ",
    "concept" : [{
      "code" : "18001",
      "display" : "FLORENCIA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,749138704, Longitude: -75,55823906)"
    },
    {
      "code" : "18029",
      "display" : "ALBANIA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,22786549, Longitude: -75,88232651)"
    },
    {
      "code" : "18094",
      "display" : "BELÉN DE LOS ANDAQUÍES",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,536174657, Longitude: -75,90947504)"
    },
    {
      "code" : "18150",
      "display" : "CARTAGENA DEL CHAIRÁ",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 0,647693081, Longitude: -74,27235499)"
    },
    {
      "code" : "18205",
      "display" : "CURILLO",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,115379292, Longitude: -75,97328452)"
    },
    {
      "code" : "18247",
      "display" : "EL DONCELLO",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,713734697, Longitude: -75,26878109)"
    },
    {
      "code" : "18256",
      "display" : "EL PAUJÍL",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,476630016, Longitude: -75,20231825)"
    },
    {
      "code" : "18410",
      "display" : "LA MONTAÑITA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,302860442, Longitude: -75,23572732)"
    },
    {
      "code" : "18460",
      "display" : "MILÁN",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,146692554, Longitude: -75,38664764)"
    },
    {
      "code" : "18479",
      "display" : "MORELIA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,38299611, Longitude: -75,67381123)"
    },
    {
      "code" : "18592",
      "display" : "PUERTO RICO",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 2,018940891, Longitude: -75,07308627)"
    },
    {
      "code" : "18610",
      "display" : "SAN JOSÉ DEL FRAGUA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,304702314, Longitude: -76,11000594)"
    },
    {
      "code" : "18753",
      "display" : "SAN VICENTE DEL CAGUÁN",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,308465061, Longitude: -74,19746971)"
    },
    {
      "code" : "18756",
      "display" : "SOLANO",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 0,096131862, Longitude: -72,32036402)"
    },
    {
      "code" : "18785",
      "display" : "SOLITA",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 0,943939454, Longitude: -75,64668544)"
    },
    {
      "code" : "18860",
      "display" : "VALPARAÍSO",
      "definition" : "Municipality of CAQUETÁ, (Latitude: 1,07534915, Longitude: -75,73779004)"
    }]
  },
  {
    "code" : "19",
    "display" : "CAUCA",
    "concept" : [{
      "code" : "19001",
      "display" : "POPAYÁN",
      "definition" : "Municipality of CAUCA, (Latitude: 2,471704362, Longitude: -76,59194419)"
    },
    {
      "code" : "19022",
      "display" : "ALMAGUER",
      "definition" : "Municipality of CAUCA, (Latitude: 1,912440521, Longitude: -76,83494519)"
    },
    {
      "code" : "19050",
      "display" : "ARGELIA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,329337283, Longitude: -77,26314906)"
    },
    {
      "code" : "19075",
      "display" : "BALBOA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,084732945, Longitude: -77,2088133)"
    },
    {
      "code" : "19100",
      "display" : "BOLÍVAR",
      "definition" : "Municipality of CAUCA, (Latitude: 1,853951938, Longitude: -76,96337454)"
    },
    {
      "code" : "19110",
      "display" : "BUENOS AIRES",
      "definition" : "Municipality of CAUCA, (Latitude: 2,988923885, Longitude: -76,62158951)"
    },
    {
      "code" : "19130",
      "display" : "CAJIBÍO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,643209848, Longitude: -76,70138914)"
    },
    {
      "code" : "19137",
      "display" : "CALDONO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,803845691, Longitude: -76,42719377)"
    },
    {
      "code" : "19142",
      "display" : "CALOTO",
      "definition" : "Municipality of CAUCA, (Latitude: 3,062875557, Longitude: -76,32127977)"
    },
    {
      "code" : "19212",
      "display" : "CORINTO",
      "definition" : "Municipality of CAUCA, (Latitude: 3,136753606, Longitude: -76,20964569)"
    },
    {
      "code" : "19256",
      "display" : "EL TAMBO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,534488312, Longitude: -77,00511207)"
    },
    {
      "code" : "19290",
      "display" : "FLORENCIA",
      "definition" : "Municipality of CAUCA, (Latitude: 1,69453474, Longitude: -77,08735723)"
    },
    {
      "code" : "19300",
      "display" : "GUACHENÉ",
      "definition" : "Municipality of CAUCA, (Latitude: 3,144389993, Longitude: -76,39234811)"
    },
    {
      "code" : "19318",
      "display" : "GUAPI",
      "definition" : "Municipality of CAUCA, (Latitude: 2,41326696, Longitude: -77,69047531)"
    },
    {
      "code" : "19355",
      "display" : "INZÁ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,499058783, Longitude: -76,13762531)"
    },
    {
      "code" : "19364",
      "display" : "JAMBALÓ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,84981013, Longitude: -76,31124919)"
    },
    {
      "code" : "19392",
      "display" : "LA SIERRA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,187473572, Longitude: -76,78228032)"
    },
    {
      "code" : "19397",
      "display" : "LA VEGA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,053933426, Longitude: -76,7588062)"
    },
    {
      "code" : "19418",
      "display" : "LÓPEZ DE MICAY",
      "definition" : "Municipality of CAUCA, (Latitude: 2,95819877, Longitude: -77,24212158)"
    },
    {
      "code" : "19450",
      "display" : "MERCADERES",
      "definition" : "Municipality of CAUCA, (Latitude: 1,793825164, Longitude: -77,18060381)"
    },
    {
      "code" : "19455",
      "display" : "MIRANDA",
      "definition" : "Municipality of CAUCA, (Latitude: 3,228235212, Longitude: -76,21670827)"
    },
    {
      "code" : "19473",
      "display" : "MORALES",
      "definition" : "Municipality of CAUCA, (Latitude: 2,773663981, Longitude: -76,74605152)"
    },
    {
      "code" : "19513",
      "display" : "PADILLA",
      "definition" : "Municipality of CAUCA, (Latitude: 3,194730618, Longitude: -76,3362418)"
    },
    {
      "code" : "19517",
      "display" : "PÁEZ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,733887702, Longitude: -75,99368264)"
    },
    {
      "code" : "19532",
      "display" : "PATÍA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,157983906, Longitude: -77,0465762)"
    },
    {
      "code" : "19533",
      "display" : "PIAMONTE",
      "definition" : "Municipality of CAUCA, (Latitude: 1,054128816, Longitude: -76,4443271)"
    },
    {
      "code" : "19548",
      "display" : "PIENDAMÓ - TUNÍA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,702420026, Longitude: -76,53770455)"
    },
    {
      "code" : "19573",
      "display" : "PUERTO TEJADA",
      "definition" : "Municipality of CAUCA, (Latitude: 3,266724205, Longitude: -76,41846353)"
    },
    {
      "code" : "19585",
      "display" : "PURACÉ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,262153618, Longitude: -76,44826938)"
    },
    {
      "code" : "19622",
      "display" : "ROSAS",
      "definition" : "Municipality of CAUCA, (Latitude: 2,260421954, Longitude: -76,74582033)"
    },
    {
      "code" : "19693",
      "display" : "SAN SEBASTIÁN",
      "definition" : "Municipality of CAUCA, (Latitude: 1,856261815, Longitude: -76,71652424)"
    },
    {
      "code" : "19698",
      "display" : "SANTANDER DE QUILICHAO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,984467338, Longitude: -76,49873145)"
    },
    {
      "code" : "19701",
      "display" : "SANTA ROSA",
      "definition" : "Municipality of CAUCA, (Latitude: 1,52002179, Longitude: -76,53876281)"
    },
    {
      "code" : "19743",
      "display" : "SILVIA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,651291894, Longitude: -76,35057356)"
    },
    {
      "code" : "19760",
      "display" : "SOTARÁ PAISPAMBA",
      "definition" : "Municipality of CAUCA, (Latitude: 2,231820541, Longitude: -76,61146633)"
    },
    {
      "code" : "19780",
      "display" : "SUÁREZ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,936865997, Longitude: -76,7458243)"
    },
    {
      "code" : "19785",
      "display" : "SUCRE",
      "definition" : "Municipality of CAUCA, (Latitude: 2,057735184, Longitude: -76,90993965)"
    },
    {
      "code" : "19807",
      "display" : "TIMBÍO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,369625312, Longitude: -76,71051932)"
    },
    {
      "code" : "19809",
      "display" : "TIMBIQUÍ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,699475127, Longitude: -77,49131577)"
    },
    {
      "code" : "19821",
      "display" : "TORIBÍO",
      "definition" : "Municipality of CAUCA, (Latitude: 2,975771999, Longitude: -76,20331566)"
    },
    {
      "code" : "19824",
      "display" : "TOTORÓ",
      "definition" : "Municipality of CAUCA, (Latitude: 2,475213085, Longitude: -76,39675937)"
    },
    {
      "code" : "19845",
      "display" : "VILLA RICA",
      "definition" : "Municipality of CAUCA, (Latitude: 3,180627317, Longitude: -76,46445558)"
    }]
  },
  {
    "code" : "20",
    "display" : "CESAR",
    "concept" : [{
      "code" : "20001",
      "display" : "VALLEDUPAR",
      "definition" : "Municipality of CESAR, (Latitude: 10,21890277, Longitude: -73,45784764)"
    },
    {
      "code" : "20011",
      "display" : "AGUACHICA",
      "definition" : "Municipality of CESAR, (Latitude: 8,248735219, Longitude: -73,6227405)"
    },
    {
      "code" : "20013",
      "display" : "AGUSTÍN CODAZZI",
      "definition" : "Municipality of CESAR, (Latitude: 9,949215908, Longitude: -73,22358244)"
    },
    {
      "code" : "20032",
      "display" : "ASTREA",
      "definition" : "Municipality of CESAR, (Latitude: 9,510727925, Longitude: -73,94214641)"
    },
    {
      "code" : "20045",
      "display" : "BECERRIL",
      "definition" : "Municipality of CESAR, (Latitude: 9,727732939, Longitude: -73,25250522)"
    },
    {
      "code" : "20060",
      "display" : "BOSCONIA",
      "definition" : "Municipality of CESAR, (Latitude: 9,946391309, Longitude: -73,86628815)"
    },
    {
      "code" : "20175",
      "display" : "CHIMICHAGUA",
      "definition" : "Municipality of CESAR, (Latitude: 9,27797765, Longitude: -73,84697903)"
    },
    {
      "code" : "20178",
      "display" : "CHIRIGUANÁ",
      "definition" : "Municipality of CESAR, (Latitude: 9,426648354, Longitude: -73,54797894)"
    },
    {
      "code" : "20228",
      "display" : "CURUMANÍ",
      "definition" : "Municipality of CESAR, (Latitude: 9,238771332, Longitude: -73,48810861)"
    },
    {
      "code" : "20238",
      "display" : "EL COPEY",
      "definition" : "Municipality of CESAR, (Latitude: 10,19995356, Longitude: -73,91282064)"
    },
    {
      "code" : "20250",
      "display" : "EL PASO",
      "definition" : "Municipality of CESAR, (Latitude: 9,683474681, Longitude: -73,73833778)"
    },
    {
      "code" : "20295",
      "display" : "GAMARRA",
      "definition" : "Municipality of CESAR, (Latitude: 8,337726622, Longitude: -73,70649199)"
    },
    {
      "code" : "20310",
      "display" : "GONZÁLEZ",
      "definition" : "Municipality of CESAR, (Latitude: 8,405516522, Longitude: -73,37537309)"
    },
    {
      "code" : "20383",
      "display" : "LA GLORIA",
      "definition" : "Municipality of CESAR, (Latitude: 8,588002247, Longitude: -73,61602384)"
    },
    {
      "code" : "20400",
      "display" : "LA JAGUA DE IBIRICO",
      "definition" : "Municipality of CESAR, (Latitude: 9,52099808, Longitude: -73,32249338)"
    },
    {
      "code" : "20443",
      "display" : "MANAURE BALCÓN DEL CESAR",
      "definition" : "Municipality of CESAR, (Latitude: 10,38027852, Longitude: -73,00706275)"
    },
    {
      "code" : "20517",
      "display" : "PAILITAS",
      "definition" : "Municipality of CESAR, (Latitude: 8,938916143, Longitude: -73,57247213)"
    },
    {
      "code" : "20550",
      "display" : "PELAYA",
      "definition" : "Municipality of CESAR, (Latitude: 8,764116734, Longitude: -73,63295546)"
    },
    {
      "code" : "20570",
      "display" : "PUEBLO BELLO",
      "definition" : "Municipality of CESAR, (Latitude: 10,41736874, Longitude: -73,61450632)"
    },
    {
      "code" : "20614",
      "display" : "RÍO DE ORO",
      "definition" : "Municipality of CESAR, (Latitude: 8,201070245, Longitude: -73,48750127)"
    },
    {
      "code" : "20621",
      "display" : "LA PAZ",
      "definition" : "Municipality of CESAR, (Latitude: 10,24440562, Longitude: -73,07824569)"
    },
    {
      "code" : "20710",
      "display" : "SAN ALBERTO",
      "definition" : "Municipality of CESAR, (Latitude: 7,769815987, Longitude: -73,47218888)"
    },
    {
      "code" : "20750",
      "display" : "SAN DIEGO",
      "definition" : "Municipality of CESAR, (Latitude: 10,16952712, Longitude: -73,2879827)"
    },
    {
      "code" : "20770",
      "display" : "SAN MARTÍN",
      "definition" : "Municipality of CESAR, (Latitude: 7,937788454, Longitude: -73,54436312)"
    },
    {
      "code" : "20787",
      "display" : "TAMALAMEQUE",
      "definition" : "Municipality of CESAR, (Latitude: 8,902075012, Longitude: -73,7633962)"
    }]
  },
  {
    "code" : "23",
    "display" : "CÓRDOBA",
    "concept" : [{
      "code" : "23001",
      "display" : "MONTERÍA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,584698016, Longitude: -75,95055079)"
    },
    {
      "code" : "23068",
      "display" : "AYAPEL",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,265768688, Longitude: -75,04868436)"
    },
    {
      "code" : "23079",
      "display" : "BUENAVISTA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,191397953, Longitude: -75,43382532)"
    },
    {
      "code" : "23090",
      "display" : "CANALETE",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,7240958, Longitude: -76,23779081)"
    },
    {
      "code" : "23162",
      "display" : "CERETÉ",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,895667051, Longitude: -75,87842391)"
    },
    {
      "code" : "23168",
      "display" : "CHIMÁ",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,11024941, Longitude: -75,65237351)"
    },
    {
      "code" : "23182",
      "display" : "CHINÚ",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,053287104, Longitude: -75,37387363)"
    },
    {
      "code" : "23189",
      "display" : "CIÉNAGA DE ORO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,841811894, Longitude: -75,60779829)"
    },
    {
      "code" : "23300",
      "display" : "COTORRA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,071460219, Longitude: -75,75459276)"
    },
    {
      "code" : "23350",
      "display" : "LA APARTADA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,052218422, Longitude: -75,28816022)"
    },
    {
      "code" : "23417",
      "display" : "LORICA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,165034998, Longitude: -75,90978124)"
    },
    {
      "code" : "23419",
      "display" : "LOS CÓRDOBAS",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,823307063, Longitude: -76,3430552)"
    },
    {
      "code" : "23464",
      "display" : "MOMIL",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,265461621, Longitude: -75,65090876)"
    },
    {
      "code" : "23466",
      "display" : "MONTELÍBANO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 7,866432635, Longitude: -75,87533926)"
    },
    {
      "code" : "23500",
      "display" : "MOÑITOS",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,190515343, Longitude: -76,11931709)"
    },
    {
      "code" : "23555",
      "display" : "PLANETA RICA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,181108488, Longitude: -75,68923803)"
    },
    {
      "code" : "23570",
      "display" : "PUEBLO NUEVO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,481339568, Longitude: -75,40516154)"
    },
    {
      "code" : "23574",
      "display" : "PUERTO ESCONDIDO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,988667731, Longitude: -76,19405912)"
    },
    {
      "code" : "23580",
      "display" : "PUERTO LIBERTADOR",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 7,711515736, Longitude: -75,77123224)"
    },
    {
      "code" : "23586",
      "display" : "PURÍSIMA DE LA CONCEPCIÓN",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,282386127, Longitude: -75,72129392)"
    },
    {
      "code" : "23660",
      "display" : "SAHAGÚN",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,799007016, Longitude: -75,42925664)"
    },
    {
      "code" : "23670",
      "display" : "SAN ANDRÉS DE SOTAVENTO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,121296353, Longitude: -75,52091711)"
    },
    {
      "code" : "23672",
      "display" : "SAN ANTERO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,359667489, Longitude: -75,78700252)"
    },
    {
      "code" : "23675",
      "display" : "SAN BERNARDO DEL VIENTO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,330098329, Longitude: -75,97623858)"
    },
    {
      "code" : "23678",
      "display" : "SAN CARLOS",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,706464263, Longitude: -75,69251825)"
    },
    {
      "code" : "23682",
      "display" : "SAN JOSÉ DE URÉ",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 7,753054395, Longitude: -75,5672474)"
    },
    {
      "code" : "23686",
      "display" : "SAN PELAYO",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,987777392, Longitude: -75,90958771)"
    },
    {
      "code" : "23807",
      "display" : "TIERRALTA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 7,813896829, Longitude: -76,16846678)"
    },
    {
      "code" : "23815",
      "display" : "TUCHÍN",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 9,224630803, Longitude: -75,54410593)"
    },
    {
      "code" : "23855",
      "display" : "VALENCIA",
      "definition" : "Municipality of CÓRDOBA, (Latitude: 8,219904128, Longitude: -76,2213286)"
    }]
  },
  {
    "code" : "25",
    "display" : "CUNDINAMARCA",
    "concept" : [{
      "code" : "25001",
      "display" : "AGUA DE DIOS",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,372744676, Longitude: -74,67111051)"
    },
    {
      "code" : "25019",
      "display" : "ALBÁN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,891121638, Longitude: -74,44278432)"
    },
    {
      "code" : "25035",
      "display" : "ANAPOIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,559962881, Longitude: -74,5256953)"
    },
    {
      "code" : "25040",
      "display" : "ANOLAIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,789313614, Longitude: -74,46194256)"
    },
    {
      "code" : "25053",
      "display" : "ARBELÁEZ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,232786985, Longitude: -74,39576291)"
    },
    {
      "code" : "25086",
      "display" : "BELTRÁN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,791721105, Longitude: -74,71491399)"
    },
    {
      "code" : "25095",
      "display" : "BITUIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,847821091, Longitude: -74,52862766)"
    },
    {
      "code" : "25099",
      "display" : "BOJACÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,705576252, Longitude: -74,3354077)"
    },
    {
      "code" : "25120",
      "display" : "CABRERA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 3,91861924, Longitude: -74,44615606)"
    },
    {
      "code" : "25123",
      "display" : "CACHIPAY",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,723063341, Longitude: -74,45919528)"
    },
    {
      "code" : "25126",
      "display" : "CAJICÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,930402779, Longitude: -74,02985115)"
    },
    {
      "code" : "25148",
      "display" : "CAPARRAPÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,381501399, Longitude: -74,52123595)"
    },
    {
      "code" : "25151",
      "display" : "CÁQUEZA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,402259457, Longitude: -73,94482435)"
    },
    {
      "code" : "25154",
      "display" : "CARMEN DE CARUPA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,338856556, Longitude: -73,92614817)"
    },
    {
      "code" : "25168",
      "display" : "CHAGUANÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,95425175, Longitude: -74,63090139)"
    },
    {
      "code" : "25175",
      "display" : "CHÍA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,857823671, Longitude: -74,03809539)"
    },
    {
      "code" : "25178",
      "display" : "CHIPAQUE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,463746629, Longitude: -74,04605246)"
    },
    {
      "code" : "25181",
      "display" : "CHOACHÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,578183896, Longitude: -73,95290054)"
    },
    {
      "code" : "25183",
      "display" : "CHOCONTÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,118419271, Longitude: -73,68068583)"
    },
    {
      "code" : "25200",
      "display" : "COGUA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,103127532, Longitude: -73,97536559)"
    },
    {
      "code" : "25214",
      "display" : "COTA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,76754674, Longitude: -74,1415583)"
    },
    {
      "code" : "25224",
      "display" : "CUCUNUBÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,230308105, Longitude: -73,78001885)"
    },
    {
      "code" : "25245",
      "display" : "EL COLEGIO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,556947085, Longitude: -74,42658478)"
    },
    {
      "code" : "25258",
      "display" : "EL PEÑÓN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,261728244, Longitude: -74,30830564)"
    },
    {
      "code" : "25260",
      "display" : "EL ROSAL",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,879723016, Longitude: -74,23802273)"
    },
    {
      "code" : "25269",
      "display" : "FACATATIVÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,834052334, Longitude: -74,3380229)"
    },
    {
      "code" : "25279",
      "display" : "FÓMEQUE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,528568462, Longitude: -73,79705267)"
    },
    {
      "code" : "25281",
      "display" : "FOSCA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,316280072, Longitude: -73,95286784)"
    },
    {
      "code" : "25286",
      "display" : "FUNZA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,743996711, Longitude: -74,19865992)"
    },
    {
      "code" : "25288",
      "display" : "FÚQUENE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,416288902, Longitude: -73,77059829)"
    },
    {
      "code" : "25290",
      "display" : "FUSAGASUGÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,323534028, Longitude: -74,38859114)"
    },
    {
      "code" : "25293",
      "display" : "GACHALÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,65495513, Longitude: -73,51055381)"
    },
    {
      "code" : "25295",
      "display" : "GACHANCIPÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,01001953, Longitude: -73,87671759)"
    },
    {
      "code" : "25297",
      "display" : "GACHETÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,867551134, Longitude: -73,61773287)"
    },
    {
      "code" : "25299",
      "display" : "GAMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,723573464, Longitude: -73,60054441)"
    },
    {
      "code" : "25307",
      "display" : "GIRARDOT",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,338154518, Longitude: -74,81143922)"
    },
    {
      "code" : "25312",
      "display" : "GRANADA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,523484884, Longitude: -74,33724619)"
    },
    {
      "code" : "25317",
      "display" : "GUACHETÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,387291542, Longitude: -73,69328234)"
    },
    {
      "code" : "25320",
      "display" : "GUADUAS",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,173554764, Longitude: -74,64014651)"
    },
    {
      "code" : "25322",
      "display" : "GUASCA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,801276832, Longitude: -73,84643485)"
    },
    {
      "code" : "25324",
      "display" : "GUATAQUÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,516381655, Longitude: -74,78257788)"
    },
    {
      "code" : "25326",
      "display" : "GUATAVITA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,91158717, Longitude: -73,78648564)"
    },
    {
      "code" : "25328",
      "display" : "GUAYABAL DE SÍQUIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,866310254, Longitude: -74,4767709)"
    },
    {
      "code" : "25335",
      "display" : "GUAYABETAL",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,231875945, Longitude: -73,83543981)"
    },
    {
      "code" : "25339",
      "display" : "GUTIÉRREZ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,166089563, Longitude: -74,0246527)"
    },
    {
      "code" : "25368",
      "display" : "JERUSALÉN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,571350254, Longitude: -74,68915854)"
    },
    {
      "code" : "25372",
      "display" : "JUNÍN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,705170789, Longitude: -73,69247873)"
    },
    {
      "code" : "25377",
      "display" : "LA CALERA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,700785443, Longitude: -73,92939921)"
    },
    {
      "code" : "25386",
      "display" : "LA MESA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,650773167, Longitude: -74,47321717)"
    },
    {
      "code" : "25394",
      "display" : "LA PALMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,333400646, Longitude: -74,40807863)"
    },
    {
      "code" : "25398",
      "display" : "LA PEÑA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,20459882, Longitude: -74,40786611)"
    },
    {
      "code" : "25402",
      "display" : "LA VEGA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,978619842, Longitude: -74,33936061)"
    },
    {
      "code" : "25407",
      "display" : "LENGUAZAQUE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,303637171, Longitude: -73,68153228)"
    },
    {
      "code" : "25426",
      "display" : "MACHETÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,040349198, Longitude: -73,61738241)"
    },
    {
      "code" : "25430",
      "display" : "MADRID",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,75156751, Longitude: -74,2896305)"
    },
    {
      "code" : "25436",
      "display" : "MANTA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,976881151, Longitude: -73,56313741)"
    },
    {
      "code" : "25438",
      "display" : "MEDINA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,484437919, Longitude: -73,40598487)"
    },
    {
      "code" : "25473",
      "display" : "MOSQUERA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,672714223, Longitude: -74,23573194)"
    },
    {
      "code" : "25483",
      "display" : "NARIÑO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,407952015, Longitude: -74,80565317)"
    },
    {
      "code" : "25486",
      "display" : "NEMOCÓN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,093705358, Longitude: -73,88380238)"
    },
    {
      "code" : "25488",
      "display" : "NILO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,294780933, Longitude: -74,614695)"
    },
    {
      "code" : "25489",
      "display" : "NIMAIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,121445325, Longitude: -74,39737048)"
    },
    {
      "code" : "25491",
      "display" : "NOCAIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,066110761, Longitude: -74,38975476)"
    },
    {
      "code" : "25506",
      "display" : "VENECIA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,063342074, Longitude: -74,45259796)"
    },
    {
      "code" : "25513",
      "display" : "PACHO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,168367634, Longitude: -74,16336544)"
    },
    {
      "code" : "25518",
      "display" : "PAIME",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,387647345, Longitude: -74,16395696)"
    },
    {
      "code" : "25524",
      "display" : "PANDI",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,180497268, Longitude: -74,4711213)"
    },
    {
      "code" : "25530",
      "display" : "PARATEBUENO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,368158959, Longitude: -73,2416614)"
    },
    {
      "code" : "25535",
      "display" : "PASCA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,293733611, Longitude: -74,27396924)"
    },
    {
      "code" : "25572",
      "display" : "PUERTO SALGAR",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,619752748, Longitude: -74,5801923)"
    },
    {
      "code" : "25580",
      "display" : "PULÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,691336253, Longitude: -74,68074404)"
    },
    {
      "code" : "25592",
      "display" : "QUEBRADANEGRA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,09998103, Longitude: -74,4945107)"
    },
    {
      "code" : "25594",
      "display" : "QUETAME",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,334589044, Longitude: -73,85264561)"
    },
    {
      "code" : "25596",
      "display" : "QUIPILE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,726907976, Longitude: -74,55359926)"
    },
    {
      "code" : "25599",
      "display" : "APULO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,537711619, Longitude: -74,59124656)"
    },
    {
      "code" : "25612",
      "display" : "RICAURTE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,307363489, Longitude: -74,72943403)"
    },
    {
      "code" : "25645",
      "display" : "SAN ANTONIO DEL TEQUENDAMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,599741357, Longitude: -74,34490342)"
    },
    {
      "code" : "25649",
      "display" : "SAN BERNARDO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,140958464, Longitude: -74,35397692)"
    },
    {
      "code" : "25653",
      "display" : "SAN CAYETANO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,314600423, Longitude: -74,07232077)"
    },
    {
      "code" : "25658",
      "display" : "SAN FRANCISCO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,964100703, Longitude: -74,27217129)"
    },
    {
      "code" : "25662",
      "display" : "SAN JUAN DE RIOSECO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,814537831, Longitude: -74,61525985)"
    },
    {
      "code" : "25718",
      "display" : "SASAIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,946805263, Longitude: -74,41230921)"
    },
    {
      "code" : "25736",
      "display" : "SESQUILÉ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,000633875, Longitude: -73,77206544)"
    },
    {
      "code" : "25740",
      "display" : "SIBATÉ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,465970004, Longitude: -74,26328963)"
    },
    {
      "code" : "25743",
      "display" : "SILVANIA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,436967141, Longitude: -74,37050903)"
    },
    {
      "code" : "25745",
      "display" : "SIMIJACA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,509773128, Longitude: -73,84519164)"
    },
    {
      "code" : "25754",
      "display" : "SOACHA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,581866267, Longitude: -74,24029696)"
    },
    {
      "code" : "25758",
      "display" : "SOPÓ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,888060112, Longitude: -73,96587528)"
    },
    {
      "code" : "25769",
      "display" : "SUBACHOQUE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,970358034, Longitude: -74,15689923)"
    },
    {
      "code" : "25772",
      "display" : "SUESCA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,122728461, Longitude: -73,82427313)"
    },
    {
      "code" : "25777",
      "display" : "SUPATÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,061692703, Longitude: -74,23138328)"
    },
    {
      "code" : "25779",
      "display" : "SUSA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,440092358, Longitude: -73,82392529)"
    },
    {
      "code" : "25781",
      "display" : "SUTATAUSA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,242909347, Longitude: -73,85540343)"
    },
    {
      "code" : "25785",
      "display" : "TABIO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,951520046, Longitude: -74,08449648)"
    },
    {
      "code" : "25793",
      "display" : "TAUSA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,170527212, Longitude: -73,95819594)"
    },
    {
      "code" : "25797",
      "display" : "TENA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,666608192, Longitude: -74,36764956)"
    },
    {
      "code" : "25799",
      "display" : "TENJO",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,838548601, Longitude: -74,14680287)"
    },
    {
      "code" : "25805",
      "display" : "TIBACUY",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,321357899, Longitude: -74,48667274)"
    },
    {
      "code" : "25807",
      "display" : "TIBIRITA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,084102682, Longitude: -73,51362546)"
    },
    {
      "code" : "25815",
      "display" : "TOCAIMA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,452072974, Longitude: -74,64864406)"
    },
    {
      "code" : "25817",
      "display" : "TOCANCIPÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,968852913, Longitude: -73,92887021)"
    },
    {
      "code" : "25823",
      "display" : "TOPAIPÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,355688386, Longitude: -74,28963994)"
    },
    {
      "code" : "25839",
      "display" : "UBALÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,803805182, Longitude: -73,47654604)"
    },
    {
      "code" : "25841",
      "display" : "UBAQUE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,500754182, Longitude: -73,97564545)"
    },
    {
      "code" : "25843",
      "display" : "VILLA DE SAN DIEGO DE UBATÉ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,316080652, Longitude: -73,82010566)"
    },
    {
      "code" : "25845",
      "display" : "UNE",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,244611163, Longitude: -74,11187304)"
    },
    {
      "code" : "25851",
      "display" : "ÚTICA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,192795708, Longitude: -74,47780003)"
    },
    {
      "code" : "25862",
      "display" : "VERGARA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,131267542, Longitude: -74,30979229)"
    },
    {
      "code" : "25867",
      "display" : "VIANÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,914040619, Longitude: -74,54936655)"
    },
    {
      "code" : "25871",
      "display" : "VILLAGÓMEZ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,270694636, Longitude: -74,19074375)"
    },
    {
      "code" : "25873",
      "display" : "VILLAPINZÓN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,227298709, Longitude: -73,57725921)"
    },
    {
      "code" : "25875",
      "display" : "VILLETA",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,011670402, Longitude: -74,48764746)"
    },
    {
      "code" : "25878",
      "display" : "VIOTÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,436054105, Longitude: -74,48543339)"
    },
    {
      "code" : "25885",
      "display" : "YACOPÍ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,591910157, Longitude: -74,36480865)"
    },
    {
      "code" : "25898",
      "display" : "ZIPACÓN",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 4,75432173, Longitude: -74,38673444)"
    },
    {
      "code" : "25899",
      "display" : "ZIPAQUIRÁ",
      "definition" : "Municipality of CUNDINAMARCA, (Latitude: 5,06631685, Longitude: -74,04960323)"
    }]
  },
  {
    "code" : "27",
    "display" : "CHOCÓ",
    "concept" : [{
      "code" : "27001",
      "display" : "QUIBDÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,7543229, Longitude: -76,65015147)"
    },
    {
      "code" : "27006",
      "display" : "ACANDÍ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 8,383938499, Longitude: -77,26560256)"
    },
    {
      "code" : "27025",
      "display" : "ALTO BAUDÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,636740989, Longitude: -77,0842154)"
    },
    {
      "code" : "27050",
      "display" : "ATRATO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,525825084, Longitude: -76,65064357)"
    },
    {
      "code" : "27073",
      "display" : "BAGADÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,503119772, Longitude: -76,19796907)"
    },
    {
      "code" : "27075",
      "display" : "BAHÍA SOLANO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 6,162762775, Longitude: -77,41653534)"
    },
    {
      "code" : "27077",
      "display" : "BAJO BAUDÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,492865435, Longitude: -77,08271352)"
    },
    {
      "code" : "27099",
      "display" : "BOJAYÁ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 6,474666885, Longitude: -77,09933025)"
    },
    {
      "code" : "27135",
      "display" : "EL CANTÓN DEL SAN PABLO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,359661967, Longitude: -76,77255624)"
    },
    {
      "code" : "27150",
      "display" : "CARMEN DEL DARIÉN",
      "definition" : "Municipality of CHOCÓ, (Latitude: 7,033646541, Longitude: -76,97423016)"
    },
    {
      "code" : "27160",
      "display" : "CÉRTEGUI",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,389828229, Longitude: -76,52264237)"
    },
    {
      "code" : "27205",
      "display" : "CONDOTO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,070586101, Longitude: -76,50701751)"
    },
    {
      "code" : "27245",
      "display" : "EL CARMEN DE ATRATO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,810938364, Longitude: -76,19189442)"
    },
    {
      "code" : "27250",
      "display" : "EL LITORAL DEL SAN JUAN",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,272940191, Longitude: -76,98785828)"
    },
    {
      "code" : "27361",
      "display" : "ISTMINA",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,586818665, Longitude: -77,00090737)"
    },
    {
      "code" : "27372",
      "display" : "JURADÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 7,103338868, Longitude: -77,67973662)"
    },
    {
      "code" : "27413",
      "display" : "LLORÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,585101179, Longitude: -76,38544449)"
    },
    {
      "code" : "27425",
      "display" : "MEDIO ATRATO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 6,033880098, Longitude: -76,6734697)"
    },
    {
      "code" : "27430",
      "display" : "MEDIO BAUDÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,110392243, Longitude: -76,99593075)"
    },
    {
      "code" : "27450",
      "display" : "MEDIO SAN JUAN",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,621182739, Longitude: -76,80861843)"
    },
    {
      "code" : "27491",
      "display" : "NÓVITA",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,853386627, Longitude: -76,61823669)"
    },
    {
      "code" : "27495",
      "display" : "NUQUÍ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,591359844, Longitude: -77,33057439)"
    },
    {
      "code" : "27580",
      "display" : "RÍO IRÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,190995015, Longitude: -76,41996151)"
    },
    {
      "code" : "27600",
      "display" : "RÍO QUITO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,567533337, Longitude: -76,81157084)"
    },
    {
      "code" : "27615",
      "display" : "RIOSUCIO",
      "definition" : "Municipality of CHOCÓ, (Latitude: 7,389887937, Longitude: -77,24067483)"
    },
    {
      "code" : "27660",
      "display" : "SAN JOSÉ DEL PALMAR",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,958741345, Longitude: -76,28002361)"
    },
    {
      "code" : "27745",
      "display" : "SIPÍ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 4,594415157, Longitude: -76,54194459)"
    },
    {
      "code" : "27787",
      "display" : "TADÓ",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,26610158, Longitude: -76,33109547)"
    },
    {
      "code" : "27800",
      "display" : "UNGUÍA",
      "definition" : "Municipality of CHOCÓ, (Latitude: 8,117281079, Longitude: -77,10372723)"
    },
    {
      "code" : "27810",
      "display" : "UNIÓN PANAMERICANA",
      "definition" : "Municipality of CHOCÓ, (Latitude: 5,281599258, Longitude: -76,61962746)"
    }]
  },
  {
    "code" : "41",
    "display" : "HUILA",
    "concept" : [{
      "code" : "41001",
      "display" : "NEIVA",
      "definition" : "Municipality of HUILA, (Latitude: 2,993360046, Longitude: -75,27236232)"
    },
    {
      "code" : "41006",
      "display" : "ACEVEDO",
      "definition" : "Municipality of HUILA, (Latitude: 1,709114446, Longitude: -75,99664184)"
    },
    {
      "code" : "41013",
      "display" : "AGRADO",
      "definition" : "Municipality of HUILA, (Latitude: 2,26975042, Longitude: -75,71632236)"
    },
    {
      "code" : "41016",
      "display" : "AIPE",
      "definition" : "Municipality of HUILA, (Latitude: 3,243441923, Longitude: -75,27670655)"
    },
    {
      "code" : "41020",
      "display" : "ALGECIRAS",
      "definition" : "Municipality of HUILA, (Latitude: 2,49785068, Longitude: -75,29134946)"
    },
    {
      "code" : "41026",
      "display" : "ALTAMIRA",
      "definition" : "Municipality of HUILA, (Latitude: 2,07922808, Longitude: -75,76858288)"
    },
    {
      "code" : "41078",
      "display" : "BARAYA",
      "definition" : "Municipality of HUILA, (Latitude: 3,135423634, Longitude: -74,95797796)"
    },
    {
      "code" : "41132",
      "display" : "CAMPOALEGRE",
      "definition" : "Municipality of HUILA, (Latitude: 2,658666675, Longitude: -75,32943803)"
    },
    {
      "code" : "41206",
      "display" : "COLOMBIA",
      "definition" : "Municipality of HUILA, (Latitude: 3,262763564, Longitude: -74,78516117)"
    },
    {
      "code" : "41244",
      "display" : "ELÍAS",
      "definition" : "Municipality of HUILA, (Latitude: 2,022053305, Longitude: -75,94430521)"
    },
    {
      "code" : "41298",
      "display" : "GARZÓN",
      "definition" : "Municipality of HUILA, (Latitude: 2,172441496, Longitude: -75,57131243)"
    },
    {
      "code" : "41306",
      "display" : "GIGANTE",
      "definition" : "Municipality of HUILA, (Latitude: 2,371781539, Longitude: -75,51699754)"
    },
    {
      "code" : "41319",
      "display" : "GUADALUPE",
      "definition" : "Municipality of HUILA, (Latitude: 1,984394016, Longitude: -75,69693549)"
    },
    {
      "code" : "41349",
      "display" : "HOBO",
      "definition" : "Municipality of HUILA, (Latitude: 2,541654161, Longitude: -75,44781083)"
    },
    {
      "code" : "41357",
      "display" : "ÍQUIRA",
      "definition" : "Municipality of HUILA, (Latitude: 2,691517773, Longitude: -75,67383141)"
    },
    {
      "code" : "41359",
      "display" : "ISNOS",
      "definition" : "Municipality of HUILA, (Latitude: 1,945591321, Longitude: -76,18204722)"
    },
    {
      "code" : "41378",
      "display" : "LA ARGENTINA",
      "definition" : "Municipality of HUILA, (Latitude: 2,156287619, Longitude: -76,00679451)"
    },
    {
      "code" : "41396",
      "display" : "LA PLATA",
      "definition" : "Municipality of HUILA, (Latitude: 2,328076586, Longitude: -76,00117299)"
    },
    {
      "code" : "41483",
      "display" : "NÁTAGA",
      "definition" : "Municipality of HUILA, (Latitude: 2,576066285, Longitude: -75,78693757)"
    },
    {
      "code" : "41503",
      "display" : "OPORAPA",
      "definition" : "Municipality of HUILA, (Latitude: 2,061191362, Longitude: -76,04110289)"
    },
    {
      "code" : "41518",
      "display" : "PAICOL",
      "definition" : "Municipality of HUILA, (Latitude: 2,40689827, Longitude: -75,72803027)"
    },
    {
      "code" : "41524",
      "display" : "PALERMO",
      "definition" : "Municipality of HUILA, (Latitude: 2,914491967, Longitude: -75,44066118)"
    },
    {
      "code" : "41530",
      "display" : "PALESTINA",
      "definition" : "Municipality of HUILA, (Latitude: 1,68458076, Longitude: -76,1478559)"
    },
    {
      "code" : "41548",
      "display" : "PITAL",
      "definition" : "Municipality of HUILA, (Latitude: 2,259601773, Longitude: -75,8319516)"
    },
    {
      "code" : "41551",
      "display" : "PITALITO",
      "definition" : "Municipality of HUILA, (Latitude: 1,848217185, Longitude: -76,05217643)"
    },
    {
      "code" : "41615",
      "display" : "RIVERA",
      "definition" : "Municipality of HUILA, (Latitude: 2,79286115, Longitude: -75,23536868)"
    },
    {
      "code" : "41660",
      "display" : "SALADOBLANCO",
      "definition" : "Municipality of HUILA, (Latitude: 2,100382849, Longitude: -76,22897871)"
    },
    {
      "code" : "41668",
      "display" : "SAN AGUSTÍN",
      "definition" : "Municipality of HUILA, (Latitude: 1,924165493, Longitude: -76,4165655)"
    },
    {
      "code" : "41676",
      "display" : "SANTA MARÍA",
      "definition" : "Municipality of HUILA, (Latitude: 2,926265937, Longitude: -75,63359786)"
    },
    {
      "code" : "41770",
      "display" : "SUAZA",
      "definition" : "Municipality of HUILA, (Latitude: 1,870992095, Longitude: -75,80798471)"
    },
    {
      "code" : "41791",
      "display" : "TARQUI",
      "definition" : "Municipality of HUILA, (Latitude: 2,130280544, Longitude: -75,87534845)"
    },
    {
      "code" : "41797",
      "display" : "TESALIA",
      "definition" : "Municipality of HUILA, (Latitude: 2,526855132, Longitude: -75,68259642)"
    },
    {
      "code" : "41799",
      "display" : "TELLO",
      "definition" : "Municipality of HUILA, (Latitude: 3,030611777, Longitude: -75,08536553)"
    },
    {
      "code" : "41801",
      "display" : "TERUEL",
      "definition" : "Municipality of HUILA, (Latitude: 2,851852692, Longitude: -75,75988934)"
    },
    {
      "code" : "41807",
      "display" : "TIMANÁ",
      "definition" : "Municipality of HUILA, (Latitude: 1,950715226, Longitude: -75,91757649)"
    },
    {
      "code" : "41872",
      "display" : "VILLAVIEJA",
      "definition" : "Municipality of HUILA, (Latitude: 3,287057875, Longitude: -75,13838292)"
    },
    {
      "code" : "41885",
      "display" : "YAGUARÁ",
      "definition" : "Municipality of HUILA, (Latitude: 2,646563339, Longitude: -75,51592645)"
    }]
  },
  {
    "code" : "44",
    "display" : "LA GUAJIRA",
    "concept" : [{
      "code" : "44001",
      "display" : "RIOHACHA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,24297214, Longitude: -72,95876315)"
    },
    {
      "code" : "44035",
      "display" : "ALBANIA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,22869049, Longitude: -72,53209657)"
    },
    {
      "code" : "44078",
      "display" : "BARRANCAS",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,94871677, Longitude: -72,69696879)"
    },
    {
      "code" : "44090",
      "display" : "DIBULLA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,09029715, Longitude: -73,43568788)"
    },
    {
      "code" : "44098",
      "display" : "DISTRACCIÓN",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,92505107, Longitude: -72,94444027)"
    },
    {
      "code" : "44110",
      "display" : "EL MOLINO",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,63669646, Longitude: -72,8858431)"
    },
    {
      "code" : "44279",
      "display" : "FONSECA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,8283716, Longitude: -72,8018178)"
    },
    {
      "code" : "44378",
      "display" : "HATONUEVO",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,09905582, Longitude: -72,73842427)"
    },
    {
      "code" : "44420",
      "display" : "LA JAGUA DEL PILAR",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,4580941, Longitude: -73,07209193)"
    },
    {
      "code" : "44430",
      "display" : "MAICAO",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,38157764, Longitude: -72,29500818)"
    },
    {
      "code" : "44560",
      "display" : "MANAURE",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,60554263, Longitude: -72,57160392)"
    },
    {
      "code" : "44650",
      "display" : "SAN JUAN DEL CESAR",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,81311496, Longitude: -73,08659986)"
    },
    {
      "code" : "44847",
      "display" : "URIBIA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 11,99971986, Longitude: -71,74882662)"
    },
    {
      "code" : "44855",
      "display" : "URUMITA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,4947021, Longitude: -72,98623991)"
    },
    {
      "code" : "44874",
      "display" : "VILLANUEVA",
      "definition" : "Municipality of LA GUAJIRA, (Latitude: 10,58364755, Longitude: -72,97520286)"
    }]
  },
  {
    "code" : "47",
    "display" : "MAGDALENA",
    "concept" : [{
      "code" : "47001",
      "display" : "SANTA MARTA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 11,12189436, Longitude: -73,88527855)"
    },
    {
      "code" : "47030",
      "display" : "ALGARROBO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,25356475, Longitude: -74,10323027)"
    },
    {
      "code" : "47053",
      "display" : "ARACATACA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,64490877, Longitude: -73,87972257)"
    },
    {
      "code" : "47058",
      "display" : "ARIGUANÍ",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,834264955, Longitude: -74,08460085)"
    },
    {
      "code" : "47161",
      "display" : "CERRO DE SAN ANTONIO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,3132933, Longitude: -74,80834413)"
    },
    {
      "code" : "47170",
      "display" : "CHIVOLO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,09951961, Longitude: -74,52606667)"
    },
    {
      "code" : "47189",
      "display" : "CIÉNAGA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,85754552, Longitude: -74,02500493)"
    },
    {
      "code" : "47205",
      "display" : "CONCORDIA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,23284801, Longitude: -74,77810175)"
    },
    {
      "code" : "47245",
      "display" : "EL BANCO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,114930635, Longitude: -73,98105491)"
    },
    {
      "code" : "47258",
      "display" : "EL PIÑÓN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,34310988, Longitude: -74,67817756)"
    },
    {
      "code" : "47268",
      "display" : "EL RETÉN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,65961696, Longitude: -74,3251597)"
    },
    {
      "code" : "47288",
      "display" : "FUNDACIÓN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,45937818, Longitude: -73,88406518)"
    },
    {
      "code" : "47318",
      "display" : "GUAMAL",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,248004673, Longitude: -74,13968085)"
    },
    {
      "code" : "47460",
      "display" : "NUEVA GRANADA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,735998134, Longitude: -74,32840222)"
    },
    {
      "code" : "47541",
      "display" : "PEDRAZA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,15429546, Longitude: -74,83178091)"
    },
    {
      "code" : "47545",
      "display" : "PIJIÑO DEL CARMEN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,530748654, Longitude: -74,1447657)"
    },
    {
      "code" : "47551",
      "display" : "PIVIJAY",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,43303399, Longitude: -74,41251197)"
    },
    {
      "code" : "47555",
      "display" : "PLATO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,76945611, Longitude: -74,60181576)"
    },
    {
      "code" : "47570",
      "display" : "PUEBLOVIEJO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,84758901, Longitude: -74,36057942)"
    },
    {
      "code" : "47605",
      "display" : "REMOLINO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,64860351, Longitude: -74,58106823)"
    },
    {
      "code" : "47660",
      "display" : "SABANAS DE SAN ÁNGEL",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,10533028, Longitude: -74,2644392)"
    },
    {
      "code" : "47675",
      "display" : "SALAMINA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,51538178, Longitude: -74,72296972)"
    },
    {
      "code" : "47692",
      "display" : "SAN SEBASTIÁN DE BUENAVISTA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,380680272, Longitude: -74,19797988)"
    },
    {
      "code" : "47703",
      "display" : "SAN ZENÓN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,306869548, Longitude: -74,35851644)"
    },
    {
      "code" : "47707",
      "display" : "SANTA ANA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,503097215, Longitude: -74,44419381)"
    },
    {
      "code" : "47720",
      "display" : "SANTA BÁRBARA DE PINTO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,484388135, Longitude: -74,66521178)"
    },
    {
      "code" : "47745",
      "display" : "SITIONUEVO",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,89027616, Longitude: -74,62966038)"
    },
    {
      "code" : "47798",
      "display" : "TENERIFE",
      "definition" : "Municipality of MAGDALENA, (Latitude: 9,924701267, Longitude: -74,73263001)"
    },
    {
      "code" : "47960",
      "display" : "ZAPAYÁN",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,11779893, Longitude: -74,69115456)"
    },
    {
      "code" : "47980",
      "display" : "ZONA BANANERA",
      "definition" : "Municipality of MAGDALENA, (Latitude: 10,79634658, Longitude: -74,17798317)"
    }]
  },
  {
    "code" : "50",
    "display" : "META",
    "concept" : [{
      "code" : "50001",
      "display" : "VILLAVICENCIO",
      "definition" : "Municipality of META, (Latitude: 4,09166877, Longitude: -73,49291595)"
    },
    {
      "code" : "50006",
      "display" : "ACACÍAS",
      "definition" : "Municipality of META, (Latitude: 3,943383008, Longitude: -73,57135162)"
    },
    {
      "code" : "50110",
      "display" : "BARRANCA DE UPÍA",
      "definition" : "Municipality of META, (Latitude: 4,519076127, Longitude: -72,99548981)"
    },
    {
      "code" : "50124",
      "display" : "CABUYARO",
      "definition" : "Municipality of META, (Latitude: 4,315244759, Longitude: -72,95268896)"
    },
    {
      "code" : "50150",
      "display" : "CASTILLA LA NUEVA",
      "definition" : "Municipality of META, (Latitude: 3,805154089, Longitude: -73,53886668)"
    },
    {
      "code" : "50223",
      "display" : "CUBARRAL",
      "definition" : "Municipality of META, (Latitude: 3,834631516, Longitude: -74,06232494)"
    },
    {
      "code" : "50226",
      "display" : "CUMARAL",
      "definition" : "Municipality of META, (Latitude: 4,232526389, Longitude: -73,31477539)"
    },
    {
      "code" : "50245",
      "display" : "EL CALVARIO",
      "definition" : "Municipality of META, (Latitude: 4,353769888, Longitude: -73,71441684)"
    },
    {
      "code" : "50251",
      "display" : "EL CASTILLO",
      "definition" : "Municipality of META, (Latitude: 3,60282633, Longitude: -73,89445238)"
    },
    {
      "code" : "50270",
      "display" : "EL DORADO",
      "definition" : "Municipality of META, (Latitude: 3,706969785, Longitude: -73,83161892)"
    },
    {
      "code" : "50287",
      "display" : "FUENTE DE ORO",
      "definition" : "Municipality of META, (Latitude: 3,382370124, Longitude: -73,59625429)"
    },
    {
      "code" : "50313",
      "display" : "GRANADA",
      "definition" : "Municipality of META, (Latitude: 3,441051399, Longitude: -73,7611547)"
    },
    {
      "code" : "50318",
      "display" : "GUAMAL",
      "definition" : "Municipality of META, (Latitude: 3,947775585, Longitude: -73,95983864)"
    },
    {
      "code" : "50325",
      "display" : "MAPIRIPÁN",
      "definition" : "Municipality of META, (Latitude: 3,117523361, Longitude: -71,93805692)"
    },
    {
      "code" : "50330",
      "display" : "MESETAS",
      "definition" : "Municipality of META, (Latitude: 3,154771201, Longitude: -74,12454824)"
    },
    {
      "code" : "50350",
      "display" : "LA MACARENA",
      "definition" : "Municipality of META, (Latitude: 2,161863917, Longitude: -74,09488076)"
    },
    {
      "code" : "50370",
      "display" : "URIBE",
      "definition" : "Municipality of META, (Latitude: 3,047726858, Longitude: -74,43066134)"
    },
    {
      "code" : "50400",
      "display" : "LEJANÍAS",
      "definition" : "Municipality of META, (Latitude: 3,614714873, Longitude: -74,09628467)"
    },
    {
      "code" : "50450",
      "display" : "PUERTO CONCORDIA",
      "definition" : "Municipality of META, (Latitude: 2,752260112, Longitude: -72,7210941)"
    },
    {
      "code" : "50568",
      "display" : "PUERTO GAITÁN",
      "definition" : "Municipality of META, (Latitude: 4,005034467, Longitude: -71,63157429)"
    },
    {
      "code" : "50573",
      "display" : "PUERTO LÓPEZ",
      "definition" : "Municipality of META, (Latitude: 4,014298921, Longitude: -72,64570499)"
    },
    {
      "code" : "50577",
      "display" : "PUERTO LLERAS",
      "definition" : "Municipality of META, (Latitude: 3,193092925, Longitude: -73,23671436)"
    },
    {
      "code" : "50590",
      "display" : "PUERTO RICO",
      "definition" : "Municipality of META, (Latitude: 2,758083657, Longitude: -73,13780171)"
    },
    {
      "code" : "50606",
      "display" : "RESTREPO",
      "definition" : "Municipality of META, (Latitude: 4,204310977, Longitude: -73,50226037)"
    },
    {
      "code" : "50680",
      "display" : "SAN CARLOS DE GUAROA",
      "definition" : "Municipality of META, (Latitude: 3,84761678, Longitude: -73,27583401)"
    },
    {
      "code" : "50683",
      "display" : "SAN JUAN DE ARAMA",
      "definition" : "Municipality of META, (Latitude: 3,289851171, Longitude: -73,81635243)"
    },
    {
      "code" : "50686",
      "display" : "SAN JUANITO",
      "definition" : "Municipality of META, (Latitude: 4,471346322, Longitude: -73,66041355)"
    },
    {
      "code" : "50689",
      "display" : "SAN MARTÍN",
      "definition" : "Municipality of META, (Latitude: 3,515860962, Longitude: -72,65672742)"
    },
    {
      "code" : "50711",
      "display" : "VISTAHERMOSA",
      "definition" : "Municipality of META, (Latitude: 2,811616698, Longitude: -73,66652234)"
    }]
  },
  {
    "code" : "52",
    "display" : "NARIÑO",
    "concept" : [{
      "code" : "52001",
      "display" : "PASTO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,083605497, Longitude: -77,20610074)"
    },
    {
      "code" : "52019",
      "display" : "ALBÁN",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,469854084, Longitude: -77,06880947)"
    },
    {
      "code" : "52022",
      "display" : "ALDANA",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,913431916, Longitude: -77,69538731)"
    },
    {
      "code" : "52036",
      "display" : "ANCUYA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,245254077, Longitude: -77,53115777)"
    },
    {
      "code" : "52051",
      "display" : "ARBOLEDA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,480051172, Longitude: -77,12985001)"
    },
    {
      "code" : "52079",
      "display" : "BARBACOAS",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,44563774, Longitude: -78,15621072)"
    },
    {
      "code" : "52083",
      "display" : "BELÉN",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,593645287, Longitude: -77,01999366)"
    },
    {
      "code" : "52110",
      "display" : "BUESACO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,315215636, Longitude: -77,1163664)"
    },
    {
      "code" : "52203",
      "display" : "COLÓN",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,636334379, Longitude: -77,0473156)"
    },
    {
      "code" : "52207",
      "display" : "CONSACÁ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,209066732, Longitude: -77,44063921)"
    },
    {
      "code" : "52210",
      "display" : "CONTADERO",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,932667458, Longitude: -77,52808731)"
    },
    {
      "code" : "52215",
      "display" : "CÓRDOBA",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,78274688, Longitude: -77,36805903)"
    },
    {
      "code" : "52224",
      "display" : "CUASPUD CARLOSAMA",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,875426999, Longitude: -77,73591601)"
    },
    {
      "code" : "52227",
      "display" : "CUMBAL",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,944223274, Longitude: -77,95958446)"
    },
    {
      "code" : "52233",
      "display" : "CUMBITARA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,72559011, Longitude: -77,59281637)"
    },
    {
      "code" : "52240",
      "display" : "CHACHAGÜÍ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,386497844, Longitude: -77,26969022)"
    },
    {
      "code" : "52250",
      "display" : "EL CHARCO",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,216382295, Longitude: -77,99533234)"
    },
    {
      "code" : "52254",
      "display" : "EL PEÑOL",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,512283967, Longitude: -77,43050934)"
    },
    {
      "code" : "52256",
      "display" : "EL ROSARIO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,887689437, Longitude: -77,48319589)"
    },
    {
      "code" : "52258",
      "display" : "EL TABLÓN DE GÓMEZ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,409430207, Longitude: -76,98526959)"
    },
    {
      "code" : "52260",
      "display" : "EL TAMBO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,43026376, Longitude: -77,38311597)"
    },
    {
      "code" : "52287",
      "display" : "FUNES",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,957786429, Longitude: -77,39532781)"
    },
    {
      "code" : "52317",
      "display" : "GUACHUCAL",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,975037904, Longitude: -77,73758941)"
    },
    {
      "code" : "52320",
      "display" : "GUAITARILLA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,151366658, Longitude: -77,53011336)"
    },
    {
      "code" : "52323",
      "display" : "GUALMATÁN",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,928642623, Longitude: -77,58261883)"
    },
    {
      "code" : "52352",
      "display" : "ILES",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,980534037, Longitude: -77,5186573)"
    },
    {
      "code" : "52354",
      "display" : "IMUÉS",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,07287697, Longitude: -77,50150864)"
    },
    {
      "code" : "52356",
      "display" : "IPIALES",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,497708465, Longitude: -77,24047625)"
    },
    {
      "code" : "52378",
      "display" : "LA CRUZ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,584175998, Longitude: -76,92335262)"
    },
    {
      "code" : "52381",
      "display" : "LA FLORIDA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,338034371, Longitude: -77,42293041)"
    },
    {
      "code" : "52385",
      "display" : "LA LLANADA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,541847847, Longitude: -77,61781608)"
    },
    {
      "code" : "52390",
      "display" : "LA TOLA",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,56027333, Longitude: -78,23506694)"
    },
    {
      "code" : "52399",
      "display" : "LA UNIÓN",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,619697376, Longitude: -77,14284622)"
    },
    {
      "code" : "52405",
      "display" : "LEIVA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,900862361, Longitude: -77,31220073)"
    },
    {
      "code" : "52411",
      "display" : "LINARES",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,395173084, Longitude: -77,52093774)"
    },
    {
      "code" : "52418",
      "display" : "LOS ANDES",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,672601269, Longitude: -77,71054449)"
    },
    {
      "code" : "52427",
      "display" : "MAGÜÍ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,906858429, Longitude: -78,04473644)"
    },
    {
      "code" : "52435",
      "display" : "MALLAMA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,155947016, Longitude: -77,84664646)"
    },
    {
      "code" : "52473",
      "display" : "MOSQUERA",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,442493698, Longitude: -78,438827)"
    },
    {
      "code" : "52480",
      "display" : "NARIÑO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,286775273, Longitude: -77,35220367)"
    },
    {
      "code" : "52490",
      "display" : "OLAYA HERRERA",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,287856547, Longitude: -78,31219024)"
    },
    {
      "code" : "52506",
      "display" : "OSPINA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,029815854, Longitude: -77,55234944)"
    },
    {
      "code" : "52520",
      "display" : "FRANCISCO PIZARRO",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,088531925, Longitude: -78,59193099)"
    },
    {
      "code" : "52540",
      "display" : "POLICARPA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,735354202, Longitude: -77,48134359)"
    },
    {
      "code" : "52560",
      "display" : "POTOSÍ",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,785841088, Longitude: -77,52870407)"
    },
    {
      "code" : "52565",
      "display" : "PROVIDENCIA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,232864821, Longitude: -77,59844212)"
    },
    {
      "code" : "52573",
      "display" : "PUERRES",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,854351651, Longitude: -77,35032523)"
    },
    {
      "code" : "52585",
      "display" : "PUPIALES",
      "definition" : "Municipality of NARIÑO, (Latitude: 0,916769831, Longitude: -77,63336954)"
    },
    {
      "code" : "52612",
      "display" : "RICAURTE",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,147671848, Longitude: -78,05811118)"
    },
    {
      "code" : "52621",
      "display" : "ROBERTO PAYÁN",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,897581156, Longitude: -78,3811163)"
    },
    {
      "code" : "52678",
      "display" : "SAMANIEGO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,430555262, Longitude: -77,69179559)"
    },
    {
      "code" : "52683",
      "display" : "SANDONÁ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,288105409, Longitude: -77,45670068)"
    },
    {
      "code" : "52685",
      "display" : "SAN BERNARDO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,529782485, Longitude: -77,02070663)"
    },
    {
      "code" : "52687",
      "display" : "SAN LORENZO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,542139582, Longitude: -77,21872693)"
    },
    {
      "code" : "52693",
      "display" : "SAN PABLO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,681576627, Longitude: -76,97527979)"
    },
    {
      "code" : "52694",
      "display" : "SAN PEDRO DE CARTAGO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,536823494, Longitude: -77,10140325)"
    },
    {
      "code" : "52696",
      "display" : "SANTA BÁRBARA",
      "definition" : "Municipality of NARIÑO, (Latitude: 2,494420411, Longitude: -77,98256461)"
    },
    {
      "code" : "52699",
      "display" : "SANTACRUZ",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,285179376, Longitude: -77,7445744)"
    },
    {
      "code" : "52720",
      "display" : "SAPUYES",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,045287475, Longitude: -77,71810954)"
    },
    {
      "code" : "52786",
      "display" : "TAMINANGO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,591661392, Longitude: -77,32525316)"
    },
    {
      "code" : "52788",
      "display" : "TANGUA",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,064078111, Longitude: -77,35063491)"
    },
    {
      "code" : "52835",
      "display" : "SAN ANDRÉS DE TUMACO",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,574550638, Longitude: -78,61540963)"
    },
    {
      "code" : "52838",
      "display" : "TÚQUERRES",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,134440523, Longitude: -77,63073238)"
    },
    {
      "code" : "52885",
      "display" : "YACUANQUER",
      "definition" : "Municipality of NARIÑO, (Latitude: 1,125547916, Longitude: -77,42467569)"
    }]
  },
  {
    "code" : "54",
    "display" : "NORTE DE SANTANDER",
    "concept" : [{
      "code" : "54001",
      "display" : "SAN JOSÉ DE CÚCUTA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,112041811, Longitude: -72,48862641)"
    },
    {
      "code" : "54003",
      "display" : "ÁBREGO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,019834481, Longitude: -73,15850485)"
    },
    {
      "code" : "54051",
      "display" : "ARBOLEDAS",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,586048164, Longitude: -72,91705315)"
    },
    {
      "code" : "54099",
      "display" : "BOCHALEMA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,608509339, Longitude: -72,65951909)"
    },
    {
      "code" : "54109",
      "display" : "BUCARASICA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,079802239, Longitude: -72,92919926)"
    },
    {
      "code" : "54125",
      "display" : "CÁCOTA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,270560088, Longitude: -72,65212153)"
    },
    {
      "code" : "54128",
      "display" : "CÁCHIRA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,684188896, Longitude: -73,12939481)"
    },
    {
      "code" : "54172",
      "display" : "CHINÁCOTA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,583353136, Longitude: -72,58390978)"
    },
    {
      "code" : "54174",
      "display" : "CHITAGÁ",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,05161677, Longitude: -72,52544746)"
    },
    {
      "code" : "54206",
      "display" : "CONVENCIÓN",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,873159895, Longitude: -73,20007769)"
    },
    {
      "code" : "54223",
      "display" : "CUCUTILLA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,502182366, Longitude: -72,79703447)"
    },
    {
      "code" : "54239",
      "display" : "DURANIA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,746993206, Longitude: -72,67208072)"
    },
    {
      "code" : "54245",
      "display" : "EL CARMEN",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,867990035, Longitude: -73,34585922)"
    },
    {
      "code" : "54250",
      "display" : "EL TARRA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,678263671, Longitude: -73,0317597)"
    },
    {
      "code" : "54261",
      "display" : "EL ZULIA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,081200092, Longitude: -72,63152118)"
    },
    {
      "code" : "54313",
      "display" : "GRAMALOTE",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,906522991, Longitude: -72,80705582)"
    },
    {
      "code" : "54344",
      "display" : "HACARÍ",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,361831987, Longitude: -73,0782633)"
    },
    {
      "code" : "54347",
      "display" : "HERRÁN",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,493955781, Longitude: -72,49269998)"
    },
    {
      "code" : "54377",
      "display" : "LABATECA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,218372474, Longitude: -72,48281514)"
    },
    {
      "code" : "54385",
      "display" : "LA ESPERANZA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,695233593, Longitude: -73,36139672)"
    },
    {
      "code" : "54398",
      "display" : "LA PLAYA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,256757875, Longitude: -73,18789327)"
    },
    {
      "code" : "54405",
      "display" : "LOS PATIOS",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,742291094, Longitude: -72,52680784)"
    },
    {
      "code" : "54418",
      "display" : "LOURDES",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,963712759, Longitude: -72,8467029)"
    },
    {
      "code" : "54480",
      "display" : "MUTISCUA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,31694997, Longitude: -72,76834584)"
    },
    {
      "code" : "54498",
      "display" : "OCAÑA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,206637527, Longitude: -73,33765033)"
    },
    {
      "code" : "54518",
      "display" : "PAMPLONA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,379057623, Longitude: -72,67590348)"
    },
    {
      "code" : "54520",
      "display" : "PAMPLONITA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,48287886, Longitude: -72,63515401)"
    },
    {
      "code" : "54553",
      "display" : "PUERTO SANTANDER",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,329138642, Longitude: -72,41119066)"
    },
    {
      "code" : "54599",
      "display" : "RAGONVALIA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,595355974, Longitude: -72,50756622)"
    },
    {
      "code" : "54660",
      "display" : "SALAZAR",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,772747824, Longitude: -72,86769959)"
    },
    {
      "code" : "54670",
      "display" : "SAN CALIXTO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,414441404, Longitude: -73,2176038)"
    },
    {
      "code" : "54673",
      "display" : "SAN CAYETANO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,847872195, Longitude: -72,60971203)"
    },
    {
      "code" : "54680",
      "display" : "SANTIAGO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,889234454, Longitude: -72,7182541)"
    },
    {
      "code" : "54720",
      "display" : "SARDINATA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,215080767, Longitude: -72,79580961)"
    },
    {
      "code" : "54743",
      "display" : "SILOS",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,180991879, Longitude: -72,78617884)"
    },
    {
      "code" : "54800",
      "display" : "TEORAMA",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,760013794, Longitude: -73,15714097)"
    },
    {
      "code" : "54810",
      "display" : "TIBÚ",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 8,713507237, Longitude: -72,79925855)"
    },
    {
      "code" : "54820",
      "display" : "TOLEDO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,225864961, Longitude: -72,30593418)"
    },
    {
      "code" : "54871",
      "display" : "VILLA CARO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,936293173, Longitude: -72,98759418)"
    },
    {
      "code" : "54874",
      "display" : "VILLA DEL ROSARIO",
      "definition" : "Municipality of NORTE DE SANTANDER, (Latitude: 7,718635863, Longitude: -72,48361176)"
    }]
  },
  {
    "code" : "63",
    "display" : "QUINDÍO",
    "concept" : [{
      "code" : "63001",
      "display" : "ARMENIA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,499501128, Longitude: -75,72489985)"
    },
    {
      "code" : "63111",
      "display" : "BUENAVISTA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,366632382, Longitude: -75,74403734)"
    },
    {
      "code" : "63130",
      "display" : "CALARCÁ",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,467879428, Longitude: -75,65674719)"
    },
    {
      "code" : "63190",
      "display" : "CIRCASIA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,604845344, Longitude: -75,66688449)"
    },
    {
      "code" : "63212",
      "display" : "CÓRDOBA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,395975176, Longitude: -75,65132308)"
    },
    {
      "code" : "63272",
      "display" : "FILANDIA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,669325347, Longitude: -75,67146941)"
    },
    {
      "code" : "63302",
      "display" : "GÉNOVA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,180107773, Longitude: -75,76056695)"
    },
    {
      "code" : "63401",
      "display" : "LA TEBAIDA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,426884849, Longitude: -75,81927335)"
    },
    {
      "code" : "63470",
      "display" : "MONTENEGRO",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,521890945, Longitude: -75,81806594)"
    },
    {
      "code" : "63548",
      "display" : "PIJAO",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,30397934, Longitude: -75,68330417)"
    },
    {
      "code" : "63594",
      "display" : "QUIMBAYA",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,610273497, Longitude: -75,79205087)"
    },
    {
      "code" : "63690",
      "display" : "SALENTO",
      "definition" : "Municipality of QUINDÍO, (Latitude: 4,611314654, Longitude: -75,53092112)"
    }]
  },
  {
    "code" : "66",
    "display" : "RISARALDA",
    "concept" : [{
      "code" : "66001",
      "display" : "PEREIRA",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,803662773, Longitude: -75,79579093)"
    },
    {
      "code" : "66045",
      "display" : "APÍA",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,139635357, Longitude: -75,95353871)"
    },
    {
      "code" : "66075",
      "display" : "BALBOA",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,918349676, Longitude: -75,94275386)"
    },
    {
      "code" : "66088",
      "display" : "BELÉN DE UMBRÍA",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,200398696, Longitude: -75,86793893)"
    },
    {
      "code" : "66170",
      "display" : "DOSQUEBRADAS",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,842021144, Longitude: -75,66993655)"
    },
    {
      "code" : "66318",
      "display" : "GUÁTICA",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,320295966, Longitude: -75,80436659)"
    },
    {
      "code" : "66383",
      "display" : "LA CELIA",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,988127679, Longitude: -76,00822678)"
    },
    {
      "code" : "66400",
      "display" : "LA VIRGINIA",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,904704187, Longitude: -75,85208162)"
    },
    {
      "code" : "66440",
      "display" : "MARSELLA",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,942936185, Longitude: -75,7532139)"
    },
    {
      "code" : "66456",
      "display" : "MISTRATÓ",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,414078141, Longitude: -75,96135387)"
    },
    {
      "code" : "66572",
      "display" : "PUEBLO RICO",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,286295408, Longitude: -76,07359421)"
    },
    {
      "code" : "66594",
      "display" : "QUINCHÍA",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,323906864, Longitude: -75,71339683)"
    },
    {
      "code" : "66682",
      "display" : "SANTA ROSA DE CABAL",
      "definition" : "Municipality of RISARALDA, (Latitude: 4,833789828, Longitude: -75,54950174)"
    },
    {
      "code" : "66687",
      "display" : "SANTUARIO",
      "definition" : "Municipality of RISARALDA, (Latitude: 5,076100313, Longitude: -76,02286946)"
    }]
  },
  {
    "code" : "68",
    "display" : "SANTANDER",
    "concept" : [{
      "code" : "68001",
      "display" : "BUCARAMANGA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,155833544, Longitude: -73,11156997)"
    },
    {
      "code" : "68013",
      "display" : "AGUADA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,182208476, Longitude: -73,53038541)"
    },
    {
      "code" : "68020",
      "display" : "ALBANIA",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,788190519, Longitude: -73,79236929)"
    },
    {
      "code" : "68051",
      "display" : "ARATOCA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,716766585, Longitude: -73,01162697)"
    },
    {
      "code" : "68077",
      "display" : "BARBOSA",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,955617327, Longitude: -73,62345229)"
    },
    {
      "code" : "68079",
      "display" : "BARICHARA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,647062543, Longitude: -73,21518466)"
    },
    {
      "code" : "68081",
      "display" : "BARRANCABERMEJA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,054074558, Longitude: -73,78211646)"
    },
    {
      "code" : "68092",
      "display" : "BETULIA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,033255886, Longitude: -73,37872388)"
    },
    {
      "code" : "68101",
      "display" : "BOLÍVAR",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,181715586, Longitude: -73,92065703)"
    },
    {
      "code" : "68121",
      "display" : "CABRERA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,562543673, Longitude: -73,25034892)"
    },
    {
      "code" : "68132",
      "display" : "CALIFORNIA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,331565443, Longitude: -72,95131825)"
    },
    {
      "code" : "68147",
      "display" : "CAPITANEJO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,520200095, Longitude: -72,67435203)"
    },
    {
      "code" : "68152",
      "display" : "CARCASÍ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,659675274, Longitude: -72,56968434)"
    },
    {
      "code" : "68160",
      "display" : "CEPITÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,752465533, Longitude: -72,92924629)"
    },
    {
      "code" : "68162",
      "display" : "CERRITO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,903923173, Longitude: -72,64536324)"
    },
    {
      "code" : "68167",
      "display" : "CHARALÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,35099819, Longitude: -73,06101382)"
    },
    {
      "code" : "68169",
      "display" : "CHARTA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,282973001, Longitude: -72,97829057)"
    },
    {
      "code" : "68176",
      "display" : "CHIMA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,361627641, Longitude: -73,40172144)"
    },
    {
      "code" : "68179",
      "display" : "CHIPATÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,067944658, Longitude: -73,63239132)"
    },
    {
      "code" : "68190",
      "display" : "CIMITARRA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,40972961, Longitude: -74,17030427)"
    },
    {
      "code" : "68207",
      "display" : "CONCEPCIÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,76062337, Longitude: -72,61815735)"
    },
    {
      "code" : "68209",
      "display" : "CONFINES",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,342314443, Longitude: -73,25014013)"
    },
    {
      "code" : "68211",
      "display" : "CONTRATACIÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,303116611, Longitude: -73,50211527)"
    },
    {
      "code" : "68217",
      "display" : "COROMORO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,234735779, Longitude: -72,98176803)"
    },
    {
      "code" : "68229",
      "display" : "CURITÍ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,608966483, Longitude: -73,05897888)"
    },
    {
      "code" : "68235",
      "display" : "EL CARMEN DE CHUCURÍ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,664260002, Longitude: -73,56475288)"
    },
    {
      "code" : "68245",
      "display" : "EL GUACAMAYO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,236115743, Longitude: -73,4977605)"
    },
    {
      "code" : "68250",
      "display" : "EL PEÑÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,123389691, Longitude: -74,00040397)"
    },
    {
      "code" : "68255",
      "display" : "EL PLAYÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,524284721, Longitude: -73,18158192)"
    },
    {
      "code" : "68264",
      "display" : "ENCINO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,079061224, Longitude: -73,06206665)"
    },
    {
      "code" : "68266",
      "display" : "ENCISO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,65824115, Longitude: -72,68027939)"
    },
    {
      "code" : "68271",
      "display" : "FLORIÁN",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,801106291, Longitude: -73,95524931)"
    },
    {
      "code" : "68276",
      "display" : "FLORIDABLANCA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,079704598, Longitude: -73,0679925)"
    },
    {
      "code" : "68296",
      "display" : "GALÁN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,671810994, Longitude: -73,32467124)"
    },
    {
      "code" : "68298",
      "display" : "GÁMBITA",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,924383558, Longitude: -73,31939934)"
    },
    {
      "code" : "68307",
      "display" : "GIRÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,976734127, Longitude: -73,205267)"
    },
    {
      "code" : "68318",
      "display" : "GUACA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,9434341, Longitude: -72,82369873)"
    },
    {
      "code" : "68320",
      "display" : "GUADALUPE",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,233278248, Longitude: -73,40977445)"
    },
    {
      "code" : "68322",
      "display" : "GUAPOTÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,319299865, Longitude: -73,33115275)"
    },
    {
      "code" : "68324",
      "display" : "GUAVATÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,944894844, Longitude: -73,72173671)"
    },
    {
      "code" : "68327",
      "display" : "GÜEPSA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,04656148, Longitude: -73,57847854)"
    },
    {
      "code" : "68344",
      "display" : "HATO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,559878299, Longitude: -73,36178841)"
    },
    {
      "code" : "68368",
      "display" : "JESÚS MARÍA",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,872705896, Longitude: -73,78997419)"
    },
    {
      "code" : "68370",
      "display" : "JORDÁN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,710814846, Longitude: -73,1211236)"
    },
    {
      "code" : "68377",
      "display" : "LA BELLEZA",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,895724341, Longitude: -74,04676575)"
    },
    {
      "code" : "68385",
      "display" : "LANDÁZURI",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,385234814, Longitude: -73,78760899)"
    },
    {
      "code" : "68397",
      "display" : "LA PAZ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,21737437, Longitude: -73,62977195)"
    },
    {
      "code" : "68406",
      "display" : "LEBRIJA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,204060063, Longitude: -73,29138097)"
    },
    {
      "code" : "68418",
      "display" : "LOS SANTOS",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,812162934, Longitude: -73,10785086)"
    },
    {
      "code" : "68425",
      "display" : "MACARAVITA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,513745303, Longitude: -72,58536492)"
    },
    {
      "code" : "68432",
      "display" : "MÁLAGA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,720222349, Longitude: -72,73841091)"
    },
    {
      "code" : "68444",
      "display" : "MATANZA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,348778319, Longitude: -73,05438997)"
    },
    {
      "code" : "68464",
      "display" : "MOGOTES",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,492532315, Longitude: -72,95834772)"
    },
    {
      "code" : "68468",
      "display" : "MOLAGAVITA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,643290559, Longitude: -72,81916274)"
    },
    {
      "code" : "68498",
      "display" : "OCAMONTE",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,355368858, Longitude: -73,12211833)"
    },
    {
      "code" : "68500",
      "display" : "OIBA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,225596216, Longitude: -73,27961515)"
    },
    {
      "code" : "68502",
      "display" : "ONZAGA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,335194548, Longitude: -72,81205838)"
    },
    {
      "code" : "68522",
      "display" : "PALMAR",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,525876964, Longitude: -73,28247337)"
    },
    {
      "code" : "68524",
      "display" : "PALMAS DEL SOCORRO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,391750107, Longitude: -73,28273174)"
    },
    {
      "code" : "68533",
      "display" : "PÁRAMO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,416631131, Longitude: -73,17148232)"
    },
    {
      "code" : "68547",
      "display" : "PIEDECUESTA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,97082104, Longitude: -73,01481196)"
    },
    {
      "code" : "68549",
      "display" : "PINCHOTE",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,513892626, Longitude: -73,17570986)"
    },
    {
      "code" : "68572",
      "display" : "PUENTE NACIONAL",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,831129906, Longitude: -73,67841815)"
    },
    {
      "code" : "68573",
      "display" : "PUERTO PARRA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,685278856, Longitude: -73,95761256)"
    },
    {
      "code" : "68575",
      "display" : "PUERTO WILCHES",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,398198257, Longitude: -73,8354696)"
    },
    {
      "code" : "68615",
      "display" : "RIONEGRO",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,474226085, Longitude: -73,37246417)"
    },
    {
      "code" : "68655",
      "display" : "SABANA DE TORRES",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,4065422, Longitude: -73,57131807)"
    },
    {
      "code" : "68669",
      "display" : "SAN ANDRÉS",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,796483063, Longitude: -72,81613202)"
    },
    {
      "code" : "68673",
      "display" : "SAN BENITO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,076525355, Longitude: -73,55295302)"
    },
    {
      "code" : "68679",
      "display" : "SAN GIL",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,550778765, Longitude: -73,11887911)"
    },
    {
      "code" : "68682",
      "display" : "SAN JOAQUÍN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,459879823, Longitude: -72,85471883)"
    },
    {
      "code" : "68684",
      "display" : "SAN JOSÉ DE MIRANDA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,629400185, Longitude: -72,73976423)"
    },
    {
      "code" : "68686",
      "display" : "SAN MIGUEL",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,568121541, Longitude: -72,64322497)"
    },
    {
      "code" : "68689",
      "display" : "SAN VICENTE DE CHUCURÍ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,894292346, Longitude: -73,53900334)"
    },
    {
      "code" : "68705",
      "display" : "SANTA BÁRBARA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,988084711, Longitude: -72,89608933)"
    },
    {
      "code" : "68720",
      "display" : "SANTA HELENA DEL OPÓN",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,40890734, Longitude: -73,58206609)"
    },
    {
      "code" : "68745",
      "display" : "SIMACOTA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,494231551, Longitude: -73,45910992)"
    },
    {
      "code" : "68755",
      "display" : "SOCORRO",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,462088241, Longitude: -73,24436001)"
    },
    {
      "code" : "68770",
      "display" : "SUAITA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,101499739, Longitude: -73,36225795)"
    },
    {
      "code" : "68773",
      "display" : "SUCRE",
      "definition" : "Municipality of SANTANDER, (Latitude: 5,983203734, Longitude: -73,95936235)"
    },
    {
      "code" : "68780",
      "display" : "SURATÁ",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,475402063, Longitude: -72,98779966)"
    },
    {
      "code" : "68820",
      "display" : "TONA",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,170891099, Longitude: -72,93970443)"
    },
    {
      "code" : "68855",
      "display" : "VALLE DE SAN JOSÉ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,434578919, Longitude: -73,10997171)"
    },
    {
      "code" : "68861",
      "display" : "VÉLEZ",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,00741043, Longitude: -73,69057256)"
    },
    {
      "code" : "68867",
      "display" : "VETAS",
      "definition" : "Municipality of SANTANDER, (Latitude: 7,322219563, Longitude: -72,88156901)"
    },
    {
      "code" : "68872",
      "display" : "VILLANUEVA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,685867326, Longitude: -73,16396916)"
    },
    {
      "code" : "68895",
      "display" : "ZAPATOCA",
      "definition" : "Municipality of SANTANDER, (Latitude: 6,813725566, Longitude: -73,30975044)"
    }]
  },
  {
    "code" : "70",
    "display" : "SUCRE",
    "concept" : [{
      "code" : "70001",
      "display" : "SINCELEJO",
      "definition" : "Municipality of SUCRE, (Latitude: 9,316673928, Longitude: -75,43174967)"
    },
    {
      "code" : "70110",
      "display" : "BUENAVISTA",
      "definition" : "Municipality of SUCRE, (Latitude: 9,314972282, Longitude: -74,98014057)"
    },
    {
      "code" : "70124",
      "display" : "CAIMITO",
      "definition" : "Municipality of SUCRE, (Latitude: 8,792311599, Longitude: -75,13191063)"
    },
    {
      "code" : "70204",
      "display" : "COLOSÓ",
      "definition" : "Municipality of SUCRE, (Latitude: 9,494043427, Longitude: -75,34528693)"
    },
    {
      "code" : "70215",
      "display" : "COROZAL",
      "definition" : "Municipality of SUCRE, (Latitude: 9,160624283, Longitude: -75,23858178)"
    },
    {
      "code" : "70221",
      "display" : "COVEÑAS",
      "definition" : "Municipality of SUCRE, (Latitude: 9,394449802, Longitude: -75,6574915)"
    },
    {
      "code" : "70230",
      "display" : "CHALÁN",
      "definition" : "Municipality of SUCRE, (Latitude: 9,569584598, Longitude: -75,32420908)"
    },
    {
      "code" : "70233",
      "display" : "EL ROBLE",
      "definition" : "Municipality of SUCRE, (Latitude: 9,036231591, Longitude: -75,14575038)"
    },
    {
      "code" : "70235",
      "display" : "GALERAS",
      "definition" : "Municipality of SUCRE, (Latitude: 9,135169096, Longitude: -74,98134706)"
    },
    {
      "code" : "70265",
      "display" : "GUARANDA",
      "definition" : "Municipality of SUCRE, (Latitude: 8,337828523, Longitude: -74,68734926)"
    },
    {
      "code" : "70400",
      "display" : "LA UNIÓN",
      "definition" : "Municipality of SUCRE, (Latitude: 8,811997799, Longitude: -75,28322212)"
    },
    {
      "code" : "70418",
      "display" : "LOS PALMITOS",
      "definition" : "Municipality of SUCRE, (Latitude: 9,422380117, Longitude: -75,21302191)"
    },
    {
      "code" : "70429",
      "display" : "MAJAGUAL",
      "definition" : "Municipality of SUCRE, (Latitude: 8,546148134, Longitude: -74,71037883)"
    },
    {
      "code" : "70473",
      "display" : "MORROA",
      "definition" : "Municipality of SUCRE, (Latitude: 9,392496685, Longitude: -75,32718744)"
    },
    {
      "code" : "70508",
      "display" : "OVEJAS",
      "definition" : "Municipality of SUCRE, (Latitude: 9,549655271, Longitude: -75,18855916)"
    },
    {
      "code" : "70523",
      "display" : "PALMITO",
      "definition" : "Municipality of SUCRE, (Latitude: 9,334940293, Longitude: -75,56199027)"
    },
    {
      "code" : "70670",
      "display" : "SAMPUÉS",
      "definition" : "Municipality of SUCRE, (Latitude: 9,165188649, Longitude: -75,36027422)"
    },
    {
      "code" : "70678",
      "display" : "SAN BENITO ABAD",
      "definition" : "Municipality of SUCRE, (Latitude: 8,835634919, Longitude: -74,96469398)"
    },
    {
      "code" : "70702",
      "display" : "SAN JUAN DE BETULIA",
      "definition" : "Municipality of SUCRE, (Latitude: 9,292019071, Longitude: -75,21363579)"
    },
    {
      "code" : "70708",
      "display" : "SAN MARCOS",
      "definition" : "Municipality of SUCRE, (Latitude: 8,589220102, Longitude: -75,17249955)"
    },
    {
      "code" : "70713",
      "display" : "SAN ONOFRE",
      "definition" : "Municipality of SUCRE, (Latitude: 9,814599536, Longitude: -75,50522919)"
    },
    {
      "code" : "70717",
      "display" : "SAN PEDRO",
      "definition" : "Municipality of SUCRE, (Latitude: 9,396835638, Longitude: -75,03741815)"
    },
    {
      "code" : "70742",
      "display" : "SAN LUIS DE SINCÉ",
      "definition" : "Municipality of SUCRE, (Latitude: 9,256299047, Longitude: -75,09397089)"
    },
    {
      "code" : "70771",
      "display" : "SUCRE",
      "definition" : "Municipality of SUCRE, (Latitude: 8,814333477, Longitude: -74,74753131)"
    },
    {
      "code" : "70820",
      "display" : "SANTIAGO DE TOLÚ",
      "definition" : "Municipality of SUCRE, (Latitude: 9,533810567, Longitude: -75,53543469)"
    },
    {
      "code" : "70823",
      "display" : "SAN JOSÉ DE TOLUVIEJO",
      "definition" : "Municipality of SUCRE, (Latitude: 9,490297716, Longitude: -75,44451115)"
    }]
  },
  {
    "code" : "73",
    "display" : "TOLIMA",
    "concept" : [{
      "code" : "73001",
      "display" : "IBAGUÉ",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,451921427, Longitude: -75,252591)"
    },
    {
      "code" : "73024",
      "display" : "ALPUJARRA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,390015064, Longitude: -74,94078233)"
    },
    {
      "code" : "73026",
      "display" : "ALVARADO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,582625784, Longitude: -74,98630686)"
    },
    {
      "code" : "73030",
      "display" : "AMBALEMA",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,803365246, Longitude: -74,80998676)"
    },
    {
      "code" : "73043",
      "display" : "ANZOÁTEGUI",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,623390454, Longitude: -75,20165423)"
    },
    {
      "code" : "73055",
      "display" : "ARMERO",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,006758956, Longitude: -74,84750095)"
    },
    {
      "code" : "73067",
      "display" : "ATACO",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,37749064, Longitude: -75,61373257)"
    },
    {
      "code" : "73124",
      "display" : "CAJAMARCA",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,406971283, Longitude: -75,49745918)"
    },
    {
      "code" : "73148",
      "display" : "CARMEN DE APICALÁ",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,123416795, Longitude: -74,74700246)"
    },
    {
      "code" : "73152",
      "display" : "CASABIANCA",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,007003948, Longitude: -75,19457703)"
    },
    {
      "code" : "73168",
      "display" : "CHAPARRAL",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,743693084, Longitude: -75,58986634)"
    },
    {
      "code" : "73200",
      "display" : "COELLO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,315603867, Longitude: -74,91470256)"
    },
    {
      "code" : "73217",
      "display" : "COYAIMA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,775490271, Longitude: -75,14720213)"
    },
    {
      "code" : "73226",
      "display" : "CUNDAY",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,98252395, Longitude: -74,68936908)"
    },
    {
      "code" : "73236",
      "display" : "DOLORES",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,597863274, Longitude: -74,80256674)"
    },
    {
      "code" : "73268",
      "display" : "ESPINAL",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,166476969, Longitude: -74,89352941)"
    },
    {
      "code" : "73270",
      "display" : "FALAN",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,079256598, Longitude: -74,95703372)"
    },
    {
      "code" : "73275",
      "display" : "FLANDES",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,242813257, Longitude: -74,83708638)"
    },
    {
      "code" : "73283",
      "display" : "FRESNO",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,186694812, Longitude: -75,05228995)"
    },
    {
      "code" : "73319",
      "display" : "GUAMO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,076501341, Longitude: -74,97657287)"
    },
    {
      "code" : "73347",
      "display" : "HERVEO",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,068553783, Longitude: -75,24322959)"
    },
    {
      "code" : "73349",
      "display" : "HONDA",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,179416561, Longitude: -74,78303094)"
    },
    {
      "code" : "73352",
      "display" : "ICONONZO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,133276369, Longitude: -74,53964257)"
    },
    {
      "code" : "73408",
      "display" : "LÉRIDA",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,866034592, Longitude: -74,92337178)"
    },
    {
      "code" : "73411",
      "display" : "LÍBANO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,877936755, Longitude: -75,04763076)"
    },
    {
      "code" : "73443",
      "display" : "SAN SEBASTIÁN DE MARIQUITA",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,235322593, Longitude: -74,90668089)"
    },
    {
      "code" : "73449",
      "display" : "MELGAR",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,193215498, Longitude: -74,60517497)"
    },
    {
      "code" : "73461",
      "display" : "MURILLO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,826734468, Longitude: -75,21993987)"
    },
    {
      "code" : "73483",
      "display" : "NATAGAIMA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,540518203, Longitude: -75,12200999)"
    },
    {
      "code" : "73504",
      "display" : "ORTEGA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,937793962, Longitude: -75,27824314)"
    },
    {
      "code" : "73520",
      "display" : "PALOCABILDO",
      "definition" : "Municipality of TOLIMA, (Latitude: 5,094035737, Longitude: -75,0184505)"
    },
    {
      "code" : "73547",
      "display" : "PIEDRAS",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,433764446, Longitude: -74,99879938)"
    },
    {
      "code" : "73555",
      "display" : "PLANADAS",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,09897343, Longitude: -75,81684413)"
    },
    {
      "code" : "73563",
      "display" : "PRADO",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,729166649, Longitude: -74,87247706)"
    },
    {
      "code" : "73585",
      "display" : "PURIFICACIÓN",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,854281614, Longitude: -74,87451155)"
    },
    {
      "code" : "73616",
      "display" : "RIOBLANCO",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,468077548, Longitude: -75,85481103)"
    },
    {
      "code" : "73622",
      "display" : "RONCESVALLES",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,097861181, Longitude: -75,59428027)"
    },
    {
      "code" : "73624",
      "display" : "ROVIRA",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,216730954, Longitude: -75,34758364)"
    },
    {
      "code" : "73671",
      "display" : "SALDAÑA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,912542787, Longitude: -75,01859762)"
    },
    {
      "code" : "73675",
      "display" : "SAN ANTONIO",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,926088268, Longitude: -75,50991004)"
    },
    {
      "code" : "73678",
      "display" : "SAN LUIS",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,057271684, Longitude: -75,16320806)"
    },
    {
      "code" : "73686",
      "display" : "SANTA ISABEL",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,740827622, Longitude: -75,20069946)"
    },
    {
      "code" : "73770",
      "display" : "SUÁREZ",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,969210629, Longitude: -74,84448738)"
    },
    {
      "code" : "73854",
      "display" : "VALLE DE SAN JUAN",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,182125647, Longitude: -75,17148237)"
    },
    {
      "code" : "73861",
      "display" : "VENADILLO",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,70988172, Longitude: -74,92089886)"
    },
    {
      "code" : "73870",
      "display" : "VILLAHERMOSA",
      "definition" : "Municipality of TOLIMA, (Latitude: 4,965753461, Longitude: -75,15592969)"
    },
    {
      "code" : "73873",
      "display" : "VILLARRICA",
      "definition" : "Municipality of TOLIMA, (Latitude: 3,854384097, Longitude: -74,61896623)"
    }]
  },
  {
    "code" : "76",
    "display" : "VALLE DEL CAUCA",
    "concept" : [{
      "code" : "76001",
      "display" : "SANTIAGO DE CALI",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,399043723, Longitude: -76,57649259)"
    },
    {
      "code" : "76020",
      "display" : "ALCALÁ",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,6788971, Longitude: -75,78297932)"
    },
    {
      "code" : "76036",
      "display" : "ANDALUCÍA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,153314228, Longitude: -76,16063341)"
    },
    {
      "code" : "76041",
      "display" : "ANSERMANUEVO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,795927292, Longitude: -76,02963049)"
    },
    {
      "code" : "76054",
      "display" : "ARGELIA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,704287864, Longitude: -76,14164999)"
    },
    {
      "code" : "76100",
      "display" : "BOLÍVAR",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,393118861, Longitude: -76,34982039)"
    },
    {
      "code" : "76109",
      "display" : "BUENAVENTURA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,493340766, Longitude: -77,11872832)"
    },
    {
      "code" : "76111",
      "display" : "GUADALAJARA DE BUGA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,819854318, Longitude: -75,98312419)"
    },
    {
      "code" : "76113",
      "display" : "BUGALAGRANDE",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,196852991, Longitude: -76,0896103)"
    },
    {
      "code" : "76122",
      "display" : "CAICEDONIA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,308997973, Longitude: -75,83672567)"
    },
    {
      "code" : "76126",
      "display" : "CALIMA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,923271619, Longitude: -76,64260484)"
    },
    {
      "code" : "76130",
      "display" : "CANDELARIA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,382091564, Longitude: -76,38317663)"
    },
    {
      "code" : "76147",
      "display" : "CARTAGO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,70684716, Longitude: -75,91790846)"
    },
    {
      "code" : "76233",
      "display" : "DAGUA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,649822218, Longitude: -76,72039347)"
    },
    {
      "code" : "76243",
      "display" : "EL ÁGUILA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,917562873, Longitude: -76,06601001)"
    },
    {
      "code" : "76246",
      "display" : "EL CAIRO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,756063701, Longitude: -76,21502826)"
    },
    {
      "code" : "76248",
      "display" : "EL CERRITO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,656072873, Longitude: -76,30841784)"
    },
    {
      "code" : "76250",
      "display" : "EL DOVIO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,539979729, Longitude: -76,28762701)"
    },
    {
      "code" : "76275",
      "display" : "FLORIDA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,304104295, Longitude: -76,16477307)"
    },
    {
      "code" : "76306",
      "display" : "GINEBRA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,74410441, Longitude: -76,19082004)"
    },
    {
      "code" : "76318",
      "display" : "GUACARÍ",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,759414991, Longitude: -76,34518277)"
    },
    {
      "code" : "76364",
      "display" : "JAMUNDÍ",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,213892389, Longitude: -76,62760418)"
    },
    {
      "code" : "76377",
      "display" : "LA CUMBRE",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,694303106, Longitude: -76,58989905)"
    },
    {
      "code" : "76400",
      "display" : "LA UNIÓN",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,537937391, Longitude: -76,10328983)"
    },
    {
      "code" : "76403",
      "display" : "LA VICTORIA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,483511142, Longitude: -75,96677303)"
    },
    {
      "code" : "76497",
      "display" : "OBANDO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,597588666, Longitude: -75,9491997)"
    },
    {
      "code" : "76520",
      "display" : "PALMIRA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,558392876, Longitude: -76,22779972)"
    },
    {
      "code" : "76563",
      "display" : "PRADERA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,42063665, Longitude: -76,17841841)"
    },
    {
      "code" : "76606",
      "display" : "RESTREPO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,806494973, Longitude: -76,53489853)"
    },
    {
      "code" : "76616",
      "display" : "RIOFRÍO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,109500298, Longitude: -76,37105443)"
    },
    {
      "code" : "76622",
      "display" : "ROLDANILLO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,443571848, Longitude: -76,16824249)"
    },
    {
      "code" : "76670",
      "display" : "SAN PEDRO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,98143244, Longitude: -76,20836168)"
    },
    {
      "code" : "76736",
      "display" : "SEVILLA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,193411919, Longitude: -75,88818163)"
    },
    {
      "code" : "76823",
      "display" : "TORO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,638421279, Longitude: -76,08106176)"
    },
    {
      "code" : "76828",
      "display" : "TRUJILLO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,233268116, Longitude: -76,34292699)"
    },
    {
      "code" : "76834",
      "display" : "TULUÁ",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,02840797, Longitude: -76,03250379)"
    },
    {
      "code" : "76845",
      "display" : "ULLOA",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,707718947, Longitude: -75,77835903)"
    },
    {
      "code" : "76863",
      "display" : "VERSALLES",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,644242641, Longitude: -76,25924483)"
    },
    {
      "code" : "76869",
      "display" : "VIJES",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,74365889, Longitude: -76,47064718)"
    },
    {
      "code" : "76890",
      "display" : "YOTOCO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,904130354, Longitude: -76,39080435)"
    },
    {
      "code" : "76892",
      "display" : "YUMBO",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 3,595913669, Longitude: -76,5109879)"
    },
    {
      "code" : "76895",
      "display" : "ZARZAL",
      "definition" : "Municipality of VALLE DEL CAUCA, (Latitude: 4,35359875, Longitude: -76,05065336)"
    }]
  },
  {
    "code" : "81",
    "display" : "ARAUCA",
    "concept" : [{
      "code" : "81001",
      "display" : "ARAUCA",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,796280825, Longitude: -70,50921153)"
    },
    {
      "code" : "81065",
      "display" : "ARAUQUITA",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,799338394, Longitude: -71,29827429)"
    },
    {
      "code" : "81220",
      "display" : "CRAVO NORTE",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,39654349, Longitude: -70,07381197)"
    },
    {
      "code" : "81300",
      "display" : "FORTUL",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,750907234, Longitude: -71,79124241)"
    },
    {
      "code" : "81591",
      "display" : "PUERTO RONDÓN",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,411761829, Longitude: -70,96678964)"
    },
    {
      "code" : "81736",
      "display" : "SARAVENA",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,906941714, Longitude: -71,85070757)"
    },
    {
      "code" : "81794",
      "display" : "TAME",
      "definition" : "Municipality of ARAUCA, (Latitude: 6,390650479, Longitude: -71,79178647)"
    }]
  },
  {
    "code" : "85",
    "display" : "CASANARE",
    "concept" : [{
      "code" : "85001",
      "display" : "YOPAL",
      "definition" : "Municipality of CASANARE, (Latitude: 5,242744761, Longitude: -72,25802857)"
    },
    {
      "code" : "85010",
      "display" : "AGUAZUL",
      "definition" : "Municipality of CASANARE, (Latitude: 5,126121886, Longitude: -72,54821017)"
    },
    {
      "code" : "85015",
      "display" : "CHÁMEZA",
      "definition" : "Municipality of CASANARE, (Latitude: 5,228453404, Longitude: -72,86496804)"
    },
    {
      "code" : "85125",
      "display" : "HATO COROZAL",
      "definition" : "Municipality of CASANARE, (Latitude: 6,03948032, Longitude: -71,52445752)"
    },
    {
      "code" : "85136",
      "display" : "LA SALINA",
      "definition" : "Municipality of CASANARE, (Latitude: 6,178282373, Longitude: -72,34693377)"
    },
    {
      "code" : "85139",
      "display" : "MANÍ",
      "definition" : "Municipality of CASANARE, (Latitude: 4,675769488, Longitude: -72,21280273)"
    },
    {
      "code" : "85162",
      "display" : "MONTERREY",
      "definition" : "Municipality of CASANARE, (Latitude: 4,841308642, Longitude: -72,8473434)"
    },
    {
      "code" : "85225",
      "display" : "NUNCHÍA",
      "definition" : "Municipality of CASANARE, (Latitude: 5,529181235, Longitude: -72,09251937)"
    },
    {
      "code" : "85230",
      "display" : "OROCUÉ",
      "definition" : "Municipality of CASANARE, (Latitude: 4,915139133, Longitude: -71,59873966)"
    },
    {
      "code" : "85250",
      "display" : "PAZ DE ARIPORO",
      "definition" : "Municipality of CASANARE, (Latitude: 5,779915281, Longitude: -70,86947037)"
    },
    {
      "code" : "85263",
      "display" : "PORE",
      "definition" : "Municipality of CASANARE, (Latitude: 5,663194953, Longitude: -71,92580806)"
    },
    {
      "code" : "85279",
      "display" : "RECETOR",
      "definition" : "Municipality of CASANARE, (Latitude: 5,263068507, Longitude: -72,77081831)"
    },
    {
      "code" : "85300",
      "display" : "SABANALARGA",
      "definition" : "Municipality of CASANARE, (Latitude: 4,81119011, Longitude: -72,99580655)"
    },
    {
      "code" : "85315",
      "display" : "SÁCAMA",
      "definition" : "Municipality of CASANARE, (Latitude: 6,049906435, Longitude: -72,21076163)"
    },
    {
      "code" : "85325",
      "display" : "SAN LUIS DE PALENQUE",
      "definition" : "Municipality of CASANARE, (Latitude: 5,274955665, Longitude: -71,81749276)"
    },
    {
      "code" : "85400",
      "display" : "TÁMARA",
      "definition" : "Municipality of CASANARE, (Latitude: 5,878927424, Longitude: -72,20067822)"
    },
    {
      "code" : "85410",
      "display" : "TAURAMENA",
      "definition" : "Municipality of CASANARE, (Latitude: 4,697463691, Longitude: -72,62922436)"
    },
    {
      "code" : "85430",
      "display" : "TRINIDAD",
      "definition" : "Municipality of CASANARE, (Latitude: 5,354527091, Longitude: -71,25479519)"
    },
    {
      "code" : "85440",
      "display" : "VILLANUEVA",
      "definition" : "Municipality of CASANARE, (Latitude: 4,528307719, Longitude: -72,82314281)"
    }]
  },
  {
    "code" : "86",
    "display" : "PUTUMAYO",
    "concept" : [{
      "code" : "86001",
      "display" : "MOCOA",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 1,26070915, Longitude: -76,66584349)"
    },
    {
      "code" : "86219",
      "display" : "COLÓN",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 1,204815876, Longitude: -76,97376805)"
    },
    {
      "code" : "86320",
      "display" : "ORITO",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,673756323, Longitude: -76,94313923)"
    },
    {
      "code" : "86568",
      "display" : "PUERTO ASÍS",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,433884539, Longitude: -76,52158203)"
    },
    {
      "code" : "86569",
      "display" : "PUERTO CAICEDO",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,70416861, Longitude: -76,49864415)"
    },
    {
      "code" : "86571",
      "display" : "PUERTO GUZMÁN",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,746432215, Longitude: -75,88022979)"
    },
    {
      "code" : "86573",
      "display" : "PUERTO LEGUÍZAMO",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,05947197, Longitude: -75,06479327)"
    },
    {
      "code" : "86749",
      "display" : "SIBUNDOY",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 1,228746922, Longitude: -76,91307585)"
    },
    {
      "code" : "86755",
      "display" : "SAN FRANCISCO",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 1,136071096, Longitude: -76,84726661)"
    },
    {
      "code" : "86757",
      "display" : "SAN MIGUEL",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,272449048, Longitude: -76,84510459)"
    },
    {
      "code" : "86760",
      "display" : "SANTIAGO",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 1,036021482, Longitude: -76,97751684)"
    },
    {
      "code" : "86865",
      "display" : "VALLE DEL GUAMUEZ",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,42012589, Longitude: -76,77067026)"
    },
    {
      "code" : "86885",
      "display" : "VILLAGARZÓN",
      "definition" : "Municipality of PUTUMAYO, (Latitude: 0,911149515, Longitude: -76,74495447)"
    }]
  },
  {
    "code" : "88",
    "display" : "ARCHIPIÉLAGO DE SAN ANDRÉS, PROVIDENCIA Y SANTA CATALINA",
    "concept" : [{
      "code" : "88001",
      "display" : "SAN ANDRÉS",
      "definition" : "Island of ARCHIPIÉLAGO DE SAN ANDRÉS, PROVIDENCIA Y SANTA CATALINA, (Latitude: 12,54311512, Longitude: -81,71762382)"
    },
    {
      "code" : "88564",
      "display" : "PROVIDENCIA",
      "definition" : "Municipality of ARCHIPIÉLAGO DE SAN ANDRÉS, PROVIDENCIA Y SANTA CATALINA, (Latitude: 13,3511096, Longitude: -81,37388549)"
    }]
  },
  {
    "code" : "91",
    "display" : "AMAZONAS",
    "concept" : [{
      "code" : "91001",
      "display" : "LETICIA",
      "definition" : "Municipality of AMAZONAS, (Latitude: -3,530058784, Longitude: -70,04513691)"
    },
    {
      "code" : "91263",
      "display" : "EL ENCANTO",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -1,997234795, Longitude: -72,72361566)"
    },
    {
      "code" : "91405",
      "display" : "LA CHORRERA",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -1,509799605, Longitude: -72,44442966)"
    },
    {
      "code" : "91407",
      "display" : "LA PEDRERA",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -1,550256503, Longitude: -69,94602815)"
    },
    {
      "code" : "91430",
      "display" : "LA VICTORIA",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -0,125016381, Longitude: -71,10487805)"
    },
    {
      "code" : "91460",
      "display" : "MIRITÍ - PARANÁ",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -0,687037553, Longitude: -71,1855046)"
    },
    {
      "code" : "91530",
      "display" : "PUERTO ALEGRÍA",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -0,952145073, Longitude: -73,75722748)"
    },
    {
      "code" : "91536",
      "display" : "PUERTO ARICA",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -1,91085406, Longitude: -71,1484049)"
    },
    {
      "code" : "91540",
      "display" : "PUERTO NARIÑO",
      "definition" : "Municipality of AMAZONAS, (Latitude: -3,631323222, Longitude: -70,47199039)"
    },
    {
      "code" : "91669",
      "display" : "PUERTO SANTANDER",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -1,101032624, Longitude: -71,93893358)"
    },
    {
      "code" : "91798",
      "display" : "TARAPACÁ",
      "definition" : "Non-municipalized area of AMAZONAS, (Latitude: -2,451794264, Longitude: -70,00651535)"
    }]
  },
  {
    "code" : "94",
    "display" : "GUAINÍA",
    "concept" : [{
      "code" : "94001",
      "display" : "INÍRIDA",
      "definition" : "Municipality of GUAINÍA, (Latitude: 3,516363079, Longitude: -68,00834728)"
    },
    {
      "code" : "94343",
      "display" : "BARRANCOMINAS",
      "definition" : "Municipality of GUAINÍA, (Latitude: 3,140558454, Longitude: -69,69713423)"
    },
    {
      "code" : "94883",
      "display" : "SAN FELIPE",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 2,312179782, Longitude: -67,52060569)"
    },
    {
      "code" : "94884",
      "display" : "PUERTO COLOMBIA",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 2,582829542, Longitude: -68,25799033)"
    },
    {
      "code" : "94885",
      "display" : "LA GUADALUPE",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 1,404540273, Longitude: -67,001518)"
    },
    {
      "code" : "94886",
      "display" : "CACAHUAL",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 3,38616245, Longitude: -67,58507998)"
    },
    {
      "code" : "94887",
      "display" : "PANA PANA",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 1,981055294, Longitude: -69,11440036)"
    },
    {
      "code" : "94888",
      "display" : "MORICHAL",
      "definition" : "Non-municipalized area of GUAINÍA, (Latitude: 2,421444806, Longitude: -69,84001585)"
    }]
  },
  {
    "code" : "95",
    "display" : "GUAVIARE",
    "concept" : [{
      "code" : "95001",
      "display" : "SAN JOSÉ DEL GUAVIARE",
      "definition" : "Municipality of GUAVIARE, (Latitude: 2,484286091, Longitude: -71,91916993)"
    },
    {
      "code" : "95015",
      "display" : "CALAMAR",
      "definition" : "Municipality of GUAVIARE, (Latitude: 1,613634284, Longitude: -73,0342639)"
    },
    {
      "code" : "95025",
      "display" : "EL RETORNO",
      "definition" : "Municipality of GUAVIARE, (Latitude: 2,143447362, Longitude: -72,24364869)"
    },
    {
      "code" : "95200",
      "display" : "MIRAFLORES",
      "definition" : "Municipality of GUAVIARE, (Latitude: 1,363974932, Longitude: -72,01810951)"
    }]
  },
  {
    "code" : "97",
    "display" : "VAUPÉS",
    "concept" : [{
      "code" : "97001",
      "display" : "MITÚ",
      "definition" : "Municipality of VAUPÉS, (Latitude: 1,06148231, Longitude: -70,46688401)"
    },
    {
      "code" : "97161",
      "display" : "CARURÚ",
      "definition" : "Municipality of VAUPÉS, (Latitude: 1,052762314, Longitude: -71,33093035)"
    },
    {
      "code" : "97511",
      "display" : "PACOA",
      "definition" : "Non-municipalized area of VAUPÉS, (Latitude: -0,00834364, Longitude: -70,5433061)"
    },
    {
      "code" : "97666",
      "display" : "TARAIRA",
      "definition" : "Municipality of VAUPÉS, (Latitude: -0,719822209, Longitude: -69,90776202)"
    },
    {
      "code" : "97777",
      "display" : "PAPUNAHUA",
      "definition" : "Non-municipalized area of VAUPÉS, (Latitude: 1,569312273, Longitude: -70,91166315)"
    },
    {
      "code" : "97889",
      "display" : "YAVARATÉ",
      "definition" : "Non-municipalized area of VAUPÉS, (Latitude: 0,833312241, Longitude: -69,61867754)"
    }]
  },
  {
    "code" : "99",
    "display" : "VICHADA",
    "concept" : [{
      "code" : "99001",
      "display" : "PUERTO CARREÑO",
      "definition" : "Municipality of VICHADA, (Latitude: 5,836529669, Longitude: -68,14122234)"
    },
    {
      "code" : "99524",
      "display" : "LA PRIMAVERA",
      "definition" : "Municipality of VICHADA, (Latitude: 5,517593607, Longitude: -69,62044054)"
    },
    {
      "code" : "99624",
      "display" : "SANTA ROSALÍA",
      "definition" : "Municipality of VICHADA, (Latitude: 4,968581012, Longitude: -70,65997097)"
    },
    {
      "code" : "99773",
      "display" : "CUMARIBO",
      "definition" : "Municipality of VICHADA, (Latitude: 4,262454746, Longitude: -69,52140484)"
    }]
  }]
}

```
