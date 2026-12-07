# Inicio - Guía de Implementación Coomeva v0.1.0

## Inicio

# Bienvenido

Bienvenido a la **Guía de Implementación FHIR de Coomeva Medicina Prepagada**. Este es el punto de partida para comprender cómo representar, organizar y utilizar la información clínica y administrativa del ecosistema de Coomeva con un modelo de datos compartido.

La guía está dirigida a equipos clínicos, responsables de información, arquitectos, desarrolladores, proveedores de tecnología e integradores. Sus definiciones permiten trabajar sobre una misma interpretación de los datos, desde su captura hasta su consulta e intercambio.

### Propósito y alcance

El propósito de esta guía es establecer las reglas de uso de **HL7 FHIR R4 (4.0.1)** para los escenarios de Coomeva: qué recursos utilizar, cómo relacionarlos, qué información registrar y con qué terminologías codificarla. Estas reglas constituyen una base común para desarrollar aplicaciones, integrar sistemas y organizar un repositorio de datos clínicos.

El alcance comprende la identificación de pacientes y profesionales; la red de prestadores, sedes y servicios; las atenciones ambulatorias, de urgencias y de hospitalización; los antecedentes, diagnósticos, observaciones, procedimientos, resultados y medicamentos; y los procesos de seguimiento, cobertura, coordinación y trazabilidad. También incluye perfiles para monitoreo remoto y resultados reportados por los pacientes, aplicables cuando el escenario y los datos lo requieran.

La versión **0.1.0** se encuentra en estado **borrador**. Reutiliza extensiones y terminologías del Resumen Digital de Atención en Salud (RDA) colombiano, conservando su identidad y autoría. La generación de documentos RDA requiere aplicar y validar los perfiles nacionales correspondientes, además de las reglas operacionales de esta guía.

### ¿Qué es HL7 FHIR?

**HL7 FHIR** (**Fast Healthcare Interoperability Resources**) es un estándar de HL7 International para representar y compartir información de salud. Su unidad básica es el **recurso**: una estructura con elementos, tipos de datos y significado definidos. Por ejemplo, `Patient` representa al paciente, `Encounter` una atención, `Observation` una medición o hallazgo y `MedicationRequest` una prescripción. Las referencias entre recursos permiten relacionar esos datos y conservar su contexto. Véase la [introducción oficial a FHIR R4](https://hl7.org/fhir/R4/overview.html).

#### FHIR como modelo de datos

FHIR aporta un **modelo de información clínica y administrativa** que puede orientar el diseño de las aplicaciones y la organización de sus datos. Define cómo representar identidades, eventos, resultados, estados, fechas y relaciones, y cómo asociar conceptos codificados a esa información. Los perfiles de Coomeva adaptan este modelo a sus escenarios de uso. Esta separación entre modelo de información e interfaces está descrita en la [visión de arquitectura de FHIR R4](https://hl7.org/fhir/R4/overview-arch.html).

#### FHIR para construir un CDR

Como aplicación de ese modelo, FHIR puede servir de base para construir un **repositorio de datos clínicos o CDR** (**Clinical Data Repository**): un entorno que reúne información de distintas fuentes y permite consultarla de forma longitudinal, alrededor del paciente.

En un CDR basado en FHIR, los datos de origen se transforman y validan contra los perfiles acordados; las observaciones, diagnósticos, tratamientos y resultados se vinculan con el paciente y sus atenciones; y se conserva la procedencia de la información. Así, una misma representación puede alimentar consultas clínicas, seguimiento, analítica y servicios para otras aplicaciones.

La arquitectura del CDR debe definir además la persistencia, la identificación y conciliación de pacientes, el manejo de versiones y duplicados, la calidad de los datos y los controles de acceso. FHIR proporciona el modelo y los mecanismos de intercambio; la tecnología de almacenamiento se elige según las necesidades de la solución.

#### FHIR y las aplicaciones SMART on FHIR

Los recursos también pueden ser consumidos por aplicaciones **SMART on FHIR**, como visores clínicos, herramientas de seguimiento o módulos de apoyo a la atención. SMART App Launch define patrones de autorización basados en OAuth 2.0 y mecanismos para iniciar aplicaciones con un contexto, por ejemplo, el paciente seleccionado en una historia clínica electrónica. Consulte la [especificación de SMART App Launch](https://hl7.org/fhir/smart-app-launch/).

Los perfiles de esta guía ofrecen un contrato de datos para desarrollar esas aplicaciones. Su puesta en funcionamiento requiere que la plataforma implemente las capacidades FHIR y SMART necesarias, incluidos el lanzamiento, la autorización y los permisos de acceso.

### Beneficios

* **Una interpretación compartida:** equipos clínicos y técnicos pueden acordar el significado, la estructura y el contexto de los datos.
* **Continuidad de la información:** las relaciones entre pacientes, atenciones y eventos facilitan construir una visión longitudinal de la atención.
* **Calidad verificable:** los perfiles permiten comprobar campos obligatorios, formatos, referencias, reglas de consistencia y codificaciones.
* **Reutilización del desarrollo:** los mismos recursos pueden servir a integraciones, aplicaciones, servicios del CDR y procesos de análisis.
* **Trazabilidad:** los datos pueden relacionarse con sus autores, fuentes y actividades de registro o revisión.
* **Evolución coordinada:** las versiones de la guía permiten introducir cambios y acordar su adopción entre los participantes.

### Resumen de la Guía de Implementación

La versión 0.1.0 define **52 perfiles, 11 extensiones propias y 15 artefactos terminológicos propios**, estos últimos distribuidos en **11 conjuntos de valores (ValueSet)** y **4 sistemas de códigos (CodeSystem)**. Los perfiles comprenden 39 del inventario principal y 13 de apoyo, cuya aplicación depende del escenario.

| | | | |
| :--- | :--- | :--- | :--- |
| Perfiles de recursos | 52 | 0 | 52 |
| Extensiones | 11 | 11 | 22 |
| Conjuntos de valores (ValueSet) | 11 | 24 | 35 |
| Sistemas de códigos (CodeSystem) | 4 | 23 | 27 |

En conjunto se incluyen **62 artefactos terminológicos**: 35 ValueSets y 27 CodeSystems. Esta cantidad corresponde a definiciones de artefactos, no al número de códigos ni de vocabularios independientes. Los conteos distinguen los recursos propios de las 58 definiciones reutilizadas del RDA y excluyen los recursos aportados por los paquetes base de FHIR y las demás dependencias.

La guía incorpora además **104 ejemplos sintéticos**, dos por perfil, y **13 reglas de consistencia propias**, denominadas invariantes. El [catálogo de artefactos](artifacts.md) permite consultar las definiciones y sus ejemplos.

### ¿Qué es una Guía de Implementación FHIR?

Una **Guía de Implementación**, o **IG** por sus siglas en inglés, reúne las decisiones necesarias para aplicar FHIR en un contexto concreto. Combina explicaciones para las personas con definiciones que las herramientas pueden procesar: perfiles, extensiones, terminologías, reglas y ejemplos. De esta manera, los participantes cuentan con una referencia común para construir y validar sus soluciones. La [especificación de ImplementationGuide](https://hl7.org/fhir/R4/implementationguide.html) describe cómo se organiza ese conjunto.

En Coomeva, la guía concreta el modelo de datos institucional y documenta las condiciones de uso de sus recursos. Para implementar un escenario, es necesario revisar tanto el perfil principal como los recursos relacionados y las terminologías que utiliza.

#### ¿Por qué es necesaria una Guía de Implementación FHIR si ya existe la especificación HL7 FHIR?

La especificación HL7 FHIR ha sido diseñada como un estándar internacional de propósito general, capaz de responder a las necesidades de diferentes sistemas de salud, marcos regulatorios, modelos de atención, organizaciones y soluciones tecnológicas. Por esta razón, proporciona un alto grado de flexibilidad en la representación de la información y en los mecanismos para su intercambio y utilización.

Esta flexibilidad, que constituye una de las principales fortalezas del estándar, implica que un mismo concepto o escenario de implementación pueda ser representado de diferentes maneras, todas ellas potencialmente válidas respecto a la especificación base. Sin embargo, el hecho de que dos sistemas utilicen HL7 FHIR no garantiza, por sí mismo, que puedan intercambiar, interpretar y utilizar la información de manera consistente.

Una **Guía de Implementación FHIR** permite establecer acuerdos explícitos sobre la forma en que debe utilizarse el estándar en un contexto determinado. Estos acuerdos definen los recursos que deben utilizarse, sus elementos de información, las relaciones entre ellos, las restricciones, las terminologías, las reglas de validación y, cuando corresponda, las interacciones y capacidades que deben soportar los sistemas de información.

De esta manera, una Guía de Implementación transforma la flexibilidad de la especificación base en un conjunto de reglas de implementación compartidas, documentadas y verificables, reduciendo la ambigüedad y facilitando la interoperabilidad sintáctica y semántica.

**Una Guía de Implementación no sustituye ni modifica el estándar HL7 FHIR; especializa su utilización para responder a las necesidades de un contexto específico**, preservando la conformidad con la especificación internacional.

#### ¿Por qué es necesaria una Guía de Implementación FHIR de Coomeva si ya existe la Guía de Implementación FHIR RDA?

La [Guía de Implementación FHIR del Resumen Digital de Atención en Salud (RDA)](https://vulcano.ihcecol.gov.co) responde a uno de los escenarios de implementación reglamentarios definidos por el Ministerio de Salud y Protección Social de Colombia, en el marco de la estrategia nacional de Interoperabilidad de la Historia Clínica Electrónica (IHCE). En el futuro, el Ministerio podrá definir nuevos escenarios reglamentarios de interoperabilidad, acompañados de sus respectivas Guías de Implementación FHIR.

Las Guías de Implementación FHIR de alcance reglamentario nacional tienen como propósito responder a necesidades de interés común para el sector salud. Sin embargo, por la naturaleza de su alcance, no pretenden cubrir la totalidad de las necesidades de información e interoperabilidad particulares de las instituciones prestadoras de servicios de salud, los pagadores, las compañías de medicina prepagada, los proveedores de soluciones tecnológicas y demás organizaciones del sector.

Los ecosistemas digitales de las organizaciones del sector salud requieren gestionar grandes volúmenes y una amplia diversidad de datos clínicos y administrativos que deben estar disponibles, de manera oportuna, estructurada y consistente, para soportar sus actividades y procesos asistenciales. Estas necesidades trascienden el intercambio de información requerido para el cumplimiento de las disposiciones reglamentarias y comprenden, entre otros, la continuidad asistencial, la coordinación del cuidado, la gestión del riesgo en salud, el seguimiento de los pacientes y el apoyo a la toma de decisiones clínicas.

Por esta razón, es necesario establecer especificaciones que permitan representar, compartir y utilizar la información de manera consistente entre los diferentes sistemas de información, aplicaciones, servicios y actores que conforman el ecosistema digital de cada organización, tanto en su ámbito interno como en el de sus redes integradas de atención en salud.

La **Guía de Implementación FHIR de Coomeva Medicina Prepagada** responde a estas necesidades mediante la definición de un modelo de datos clínicos y administrativos compartido, basado en el estándar HL7 FHIR, que sirve como fundamento para la interoperabilidad de sus sistemas de información, la construcción de repositorios de datos clínicos (CDR), el desarrollo de aplicaciones y la reutilización de la información en los diferentes procesos institucionales.

Esta aproximación cuenta con antecedentes en Colombia. Organizaciones como SURA, Keralty y Ecopetrol han desarrollado sus propias Guías de Implementación FHIR para responder a las necesidades particulares de sus ecosistemas de información en salud, más allá de los escenarios de interoperabilidad definidos por las autoridades nacionales.

La Guía de Implementación FHIR de Coomeva mantiene como principio de diseño la armonización con las especificaciones nacionales, procurando la reutilización de perfiles, extensiones y terminologías cuando sean aplicables. Esta estrategia busca facilitar tanto el cumplimiento de los requerimientos reglamentarios actuales como la incorporación progresiva de nuevos escenarios nacionales de interoperabilidad, sin limitar la evolución del ecosistema digital corporativo. El cumplimiento de cada escenario reglamentario deberá verificarse respecto a su correspondiente Guía de Implementación.

**La interoperabilidad no debe limitarse al cumplimiento de requerimientos reglamentarios. Debe constituir una capacidad institucional que permita compartir y utilizar la información de manera efectiva, al servicio de los procesos asistenciales, la continuidad del cuidado y la toma de decisiones.**

En consecuencia, la Guía de Implementación FHIR de Coomeva Medicina Prepagada no sustituye ni compite con la Guía de Implementación FHIR RDA. Ambas responden a necesidades y ámbitos de aplicación diferentes, pero complementarios, sustentados en un mismo estándar internacional: HL7 FHIR.

![](./diagrama-ambitos-fhir-coomeva.png)

### ¿Qué son los perfiles?

Un **perfil** adapta un recurso FHIR a un caso de uso mediante reglas expresadas en una `StructureDefinition`. Puede precisar qué elementos son obligatorios, cuántas veces pueden aparecer, qué tipos de datos y referencias se admiten, qué códigos se utilizan y qué condiciones deben cumplirse. También puede especificar el uso de extensiones. Estas adaptaciones mantienen las reglas del recurso base; véase la [documentación de perfiles de FHIR R4](https://hl7.org/fhir/R4/profiling.html).

Por ejemplo, el [perfil de paciente de Coomeva](StructureDefinition-patient-coomeva.md) define la identificación, la información demográfica y los contactos del paciente. Una instancia es un registro concreto que debe cumplir esas reglas.

Al leer un perfil, revise especialmente la **cardinalidad** y la marca **Must Support (MS)**. La cardinalidad indica cuántas ocurrencias admite un elemento: `0..1` permite omitirlo y `1..1` exige una. En esta guía, Must Support exige capacidad de captura e intercambio cuando el dato existe; por sí sola, esta marca no lo convierte en obligatorio.

Las **extensiones** permiten representar información adicional que no tiene un elemento adecuado en el recurso base. Cada extensión define su significado, tipo de dato y contexto permitido; debe utilizarse según esa definición.

### Uso de terminologías

Las terminologías permiten que los sistemas interpreten los conceptos codificados de manera consistente. Un **CodeSystem** define códigos y sus significados; un **ValueSet** selecciona los códigos de uno o varios sistemas que se pueden utilizar en un contexto. El **enlace terminológico**, o **binding**, relaciona un elemento del perfil con un ValueSet y establece el grado de exigencia de esa selección.

En un enlace `required`, debe emplearse una codificación del conjunto indicado; en uno `extensible`, debe utilizarse un concepto del conjunto cuando exista uno aplicable. Un enlace `preferred` recomienda el conjunto y uno `example` ilustra el tipo de conceptos esperado. Los detalles dependen del tipo de dato, como explica la [especificación de terminologías de FHIR R4](https://hl7.org/fhir/R4/terminologies.html).

Según el elemento, esta guía utiliza LOINC para pruebas y mediciones, SNOMED CT para conceptos clínicos y UCUM para unidades. También reutiliza catálogos nacionales, entre ellos CIE-10, CUPS, identificadores de medicamentos CUM e IUM, DIVIPOLA y tipos de identificación. La selección aplicable debe consultarse en cada perfil y ValueSet.

Al implementar una codificación, conserve el sistema de origen y el código, junto con la versión cuando corresponda. El texto descriptivo ayuda a su lectura, pero no sustituye una codificación exigida. Los cuatro CodeSystems propios —canal de contacto, calidad técnica de la medición, tipo de relación de red y complejidad del servicio— son propuestas del borrador que requieren homologación institucional antes de su adopción productiva.

### Por dónde empezar

1. **Identifique el escenario que necesita implementar.**Delimite los actores, los datos disponibles y el proceso: por ejemplo, registrar una atención, consultar resultados o incorporar mediciones al CDR.
1. **Explore el [catálogo de artefactos](artifacts.md).**Comience por[Paciente](StructureDefinition-patient-coomeva.md)y[Encuentro asistencial](StructureDefinition-encounter-coomeva.md), y continúe con los perfiles del escenario, como[Observación clínica](StructureDefinition-observation-coomeva.md).
1. **Revise las reglas y relaciones.**Consulte las cardinalidades, Must Support, extensiones, invariantes, perfiles referenciados y enlaces terminológicos. Incluya los perfiles de apoyo cuando el proceso los requiera.
1. **Estudie los ejemplos del perfil.**Utilícelos para entender la representación de los datos y preparar el mapeo desde sus sistemas de origen. Los ejemplos contienen datos sintéticos.
1. **Construya y valide sus recursos.**Use un validador compatible con FHIR R4 y las definiciones de esta versión de la guía. Compruebe estructura, terminologías, referencias y coherencia clínica con los equipos responsables.
1. **Acuerde la operación de la solución.**Defina con los participantes la versión que adoptarán, las capacidades de los servicios, los permisos y el tratamiento de errores. Para aplicaciones SMART on FHIR, revise también las capacidades SMART de la plataforma de destino.

