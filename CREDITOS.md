# Créditos académicos

## Proyecto de investigación

El *Corpus documental de Yuririapúndaro y Michoacán* es uno de los productos del proyecto *Reconstruyendo el orden territorial novohispano desde las geohumanidades digitales. Análisis geohistórico del paisaje lacustre de Yuririapúndaro (siglos XVI y XVII)*, dirigido por Mariana Favila Vázquez en el Centro de Investigaciones y Estudios Superiores en Antropología Social (CIESAS) entre 2023 y 2026.

La reunión de estas fuentes acompañó la investigación que dio lugar al libro *Quimera lacustre. Convergencias de agua y tierra en Yuririapúndaro*. El estudio de los cambios en la extensión de la laguna y de las disputas por el acceso a sus aguas exigió seguir las referencias a los mismos pueblos, tierras y obras hidráulicas en documentos de muy distinta índole. La edición digital permite consultar esos testimonios en su contexto y explorar otras preguntas sobre la historia territorial y ambiental de la Nueva España.

## Edición académica y contribuciones

### Mariana Favila Vázquez

*Profesora-investigadora del Centro de Investigaciones y Estudios Superiores en Antropología Social (CIESAS), Ciudad de México.*

**Edición académica y dirección de la investigación.** Concibió y dirigió el proyecto, realizó la búsqueda documental y seleccionó las fuentes. Participó en la transcripción y revisión paleográfica de los manuscritos, definió los criterios de análisis histórico y geográfico y supervisó y verificó las anotaciones semánticas. Tuvo a su cargo la integración del corpus, la elaboración de los metadatos y la documentación metodológica de esta edición.

### Francisco Cruz Ríos

*Investigador asociado al proyecto Flotas de la Nueva España.*

**Transcripción y revisión paleográfica.** Participó en la lectura y revisión de los manuscritos novohispanos y en la preparación de las transcripciones que se publican en este repositorio. Su trabajo incluyó el procesamiento de los documentos en Transkribus mediante herramientas de reconocimiento automático de escritura manuscrita.

### Rodrigo Vega Sánchez

*Universidad de Lancaster, Reino Unido.*

**Anotación semántica y colaboración en la transcripción paleográfica.** Realizó las anotaciones de los 18 textos de la colección, identificó y clasificó expresiones de interés para el análisis histórico y geográfico y preparó los conjuntos de datos anotados. Colaboró también en la transcripción paleográfica de algunos documentos.

## Antecedentes metodológicos y tecnológicos

Una referencia a una acequia puede ayudar a situar un lindero, explicar el funcionamiento de un molino o identificar a quienes tenían la obligación de limpiarla. Para distinguir esos usos interesa recuperar el pasaje en que se menciona la acequia y leerlo en relación con los lugares y las personas que figuran en el documento. Este vínculo entre el análisis espacial y la lectura de las fuentes orientó la preparación del corpus.

Un antecedente directo fue el proyecto *Digging into Early Colonial Mexico* (DECM), dedicado al análisis computacional de las *Relaciones Geográficas* de la Nueva España del siglo XVI. Los trabajos sobre el obispado de Michoacán permitieron explorar a escala regional la distribución de las referencias geográficas en esas descripciones. En Yuririapúndaro, el estudio de las relaciones entre aguas y tierras llevó a adaptar estos procedimientos a expedientes judiciales, mandamientos, mercedes y correspondencia.

Para transcribir los manuscritos se utilizó [Transkribus](https://www.transkribus.org/), plataforma de reconocimiento automático de escritura manuscrita (*Handwritten Text Recognition*, HTR). La [metodología de la edición](METODOLOGIA.md) explica qué versiones se seleccionaron y cómo se documentaron las diferencias entre ellas.

La anotación semántica se realizó con *GTA Annotator*, herramienta desarrollada por el equipo de la Universidad de Lancaster en el marco de sus investigaciones sobre análisis geográfico de textos (*Geographical Text Analysis*, GTA). Cada anotación conserva la posición del fragmento en la versión que se utilizó para marcarlo. Cuando se desarrollan abreviaturas o cambia la segmentación de un texto, esas posiciones pueden desplazarse.

Siguiendo el antecedente del [repositorio de DECM](https://github.com/patymurrieta/Digging-into-Early-Colonial-Mexico), esta edición reúne cada texto con sus anotaciones y la leyenda que permite interpretar los códigos. La [guía de consulta](anotaciones/README.md) muestra cómo recuperar los fragmentos y las [tablas de etiquetas](anotaciones/ONTOLOGIA_Y_FORMATOS.md) explican las diferencias entre los tres esquemas de clasificación.

## Bibliografía metodológica

### Humanidades espaciales y análisis geográfico de textos

Murrieta-Flores, Patricia, e Ian Gregory. 2015. “Further Frontiers in GIS: Extending Spatial Analysis to Textual Sources in Archaeology”. *Open Archaeology* 1 (1), 166–175. [DOI](https://doi.org/10.1515/opar-2015-0010).

El artículo explica cómo combinar la lingüística de corpus y los sistemas de información geográfica para estudiar qué se dice de un lugar en los pasajes donde se lo menciona.

### Reconocimiento de escritura manuscrita

Kahle, Philip, Sebastian Colutto, Günter Hackl y Günter Mühlberger. 2017. “Transkribus – A Service Platform for Transcription, Recognition and Retrieval of Historical Documents”. En *2017 14th IAPR International Conference on Document Analysis and Recognition (ICDAR)*, vol. 4, 19–24. IEEE. [DOI](https://doi.org/10.1109/ICDAR.2017.307).

Describe la plataforma empleada en la preparación de las transcripciones y la relación entre el análisis de la página, el reconocimiento de la escritura y la consulta del texto.

### Análisis computacional de fuentes novohispanas

Murrieta-Flores, Patricia, Diego Jiménez Badillo y Mariana Favila Vázquez. 2025. “Placing New Spain through Early Modern Big Data: Developing a Geographical Text Analysis Approach to the Relaciones Geográficas de Nueva España”. En *Knowing an Empire: Early Modern Chinese and Spanish Worlds in Dialogue*, editado por Mackenzie Cooley y Huiyi Wu, 153–180. Ann Arbor, Lever Press. [DOI del libro](https://doi.org/10.3998/mpub.14587972).

El capítulo presenta la adaptación del análisis geográfico de textos a las características lingüísticas y documentales de las *Relaciones Geográficas*. Explica el origen de los procedimientos de recuperación de información espacial que se retomaron en la investigación sobre Yuririapúndaro.

### Historia territorial de Michoacán

Favila Vázquez, Mariana, Karine Lefebvre, Pedro Sergio Urquijo Torres, Carlos Ernesto Rangel Chávez y Estefanía Santoyo Pérez. 2024. “New Spain through the Lens of Spatial Humanities: The Case of the Bishopric of Michoacán”. *International Journal of Humanities and Arts Computing* 18 (2), 167–183. [DOI](https://doi.org/10.3366/ijhac.2024.0331).

El estudio de la configuración territorial del obispado ofrece un marco regional para interpretar las referencias a los pueblos y los espacios lacustres de Yuririapúndaro.

### Conjuntos de datos y recursos digitales

Murrieta-Flores, Patricia, Diego Jiménez-Badillo, Bruno Martins, Mariana Favila-Vázquez y Raquel Liceras-Garrido. 2020. *DECM Gold Standard Corpus*. Conjunto de datos, versión 1. Figshare. [DOI](https://doi.org/10.6084/m9.figshare.12366734.v1).

Esta muestra de las *Relaciones Geográficas* se anotó manualmente con Tagtog. Permite comparar la organización de un corpus de referencia anterior con la de los materiales de Yuririapúndaro anotados en *GTA Annotator*.

*Digging into Early Colonial Mexico: A Large-Scale Computational Analysis of 16th Century Historical Sources*. [Sitio del proyecto en Lancaster](https://www.lancaster.ac.uk/digging-ecm/) y [corpus anotado en GitHub](https://github.com/patymurrieta/Digging-into-Early-Colonial-Mexico/tree/master/DECM_Corpus/DECM_Machine_Annotated_Corpus).

El sitio presenta los objetivos del proyecto. El repositorio permite examinar cómo se distribuyen los textos y los datos derivados de la anotación.

## Financiamiento y apoyo institucional

El Centro de Investigaciones y Estudios Superiores en Antropología Social (CIESAS) brindó apoyo financiero e institucional al proyecto entre 2023 y 2026. Este apoyo hizo posible la consulta de acervos, la transcripción paleográfica y el procesamiento digital de las fuentes reunidas en esta edición.

## Agradecimientos

A Rodrigo Vega Sánchez y a Francisco Cruz Ríos les agradezco de todo corazón el apoyo que me brindaron a lo largo de esta investigación. Valoro especialmente la generosidad con la que compartieron conmigo su tiempo y sus conocimientos, así como el cuidado que pusieron en la lectura de los documentos. Tuve la fortuna de contar con ambos en las distintas etapas de este trabajo. Sin su ayuda, difícilmente habría podido reunir y poner a disposición de otros investigadores el corpus que aquí se presenta.

Agradezco especialmente a la Dra. Patricia Murrieta Flores, del Tecnológico de Monterrey, la generosidad con la que ha compartido sus conocimientos y su experiencia en el campo de las humanidades digitales espaciales. Su asesoría metodológica y las facilidades que me brindó para incorporar a esta investigación herramientas desarrolladas en proyectos anteriores fueron fundamentales para el estudio de las fuentes de Yuririapúndaro.

Agradezco también las facilidades de consulta al personal del Archivo General de la Nación de México, el Archivo General de Indias, el Archivo Histórico Nacional de España, la Biblioteca Nacional de España, la Real Biblioteca del Palacio Real de Madrid y la Newberry Library. La [guía de procedencia](DERECHOS_Y_PROCEDENCIA.md) identifica los fondos y colecciones representados en el corpus.

## Forma de citación

Favila Vázquez, Mariana, ed. 2026. *Corpus documental de Yuririapúndaro y Michoacán*. Transcripciones y revisión paleográfica de Mariana Favila Vázquez y Francisco Cruz Ríos, con la colaboración de Rodrigo Vega Sánchez en la transcripción. Anotaciones semánticas de Rodrigo Vega Sánchez. [GitHub](https://github.com/MarianaFavila/corpus-documental-yuriria).

Al citar un documento individual, incluye la referencia archivística de la fuente original, las fojas correspondientes y la ruta de la versión consultada.

## Licencia de la edición

Las contribuciones originales protegidas de esta edición se ofrecen bajo [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es), con el [alcance y las excepciones descritos en la guía de derechos](DERECHOS_Y_PROCEDENCIA.md). La atribución debe reflejar las contribuciones correspondientes al material que se reutiliza.
