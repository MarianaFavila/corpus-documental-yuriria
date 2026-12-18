# Selección y tratamiento de las fuentes

## Qué representa cada registro

El [inventario principal](inventario.csv) describe cada archivo TXT. La unidad de descripción cambia con la organización de los documentos. En el ramo Tierras, por ejemplo, una fila corresponde a un expediente. En Mercedes, el volumen 13 ocupa una sola fila porque sus 19 piezas comparten un archivo. El [índice del volumen](indice_mercedes_vol13.csv) permite buscar cada pieza por beneficiario, tipo de merced, lugar y fojas.

La selección se basó en los inventarios del proyecto del 27 de septiembre de 2026. De las 45 unidades identificadas con signatura en el AGN, 36 contaban con al menos una transcripción. A esos expedientes se añadió el texto conjunto de Mercedes, volumen 13. Para el AGI, el AHN y la BNE se seleccionaron cinco transcripciones entre 80 archivos con contenido documental.

La selección reúne transcripciones con procedencia archivística documentada. Las fechas, fojas y descripciones de los asuntos proceden del inventario. Mariana Favila Vázquez y Francisco Cruz Ríos tuvieron a su cargo la transcripción y revisión paleográfica de los documentos en Transkribus. Rodrigo Vega Sánchez colaboró en algunas transcripciones y realizó las anotaciones con GTA Annotator, desarrollado por el equipo de la Universidad de Lancaster. Mariana Favila Vázquez supervisó y verificó las anotaciones. Los [créditos académicos](CREDITOS.md) detallan las contribuciones y los antecedentes de ambos procedimientos.

## Criterios de selección de versiones

- **Archivo General de la Nación (AGN).** Se eligió una transcripción de conjunto por expediente para evitar que los archivos por foja y las variantes de un mismo texto se contabilizaran como documentos independientes.
- **Archivo General de Indias (AGI).** Se eligió la exportación de Transkribus de cada relación agustina de Yuririapúndaro, Guayangareo y Cuitzeo. La signatura identifica el conjunto.
- **Archivo Histórico Nacional (AHN).** El nombre del archivo alude a una visita de 1636. El inventario describe el texto como una carta de Francisco de Ribera, obispo de Michoacán. El campo de fondo o serie se deja vacío porque la denominación de la pieza describe su género documental.
- **Biblioteca Nacional de España (BNE).** La transcripción principal procede de la exportación de Transkribus del manuscrito MSS/3047. El HTML anotado recoge otra versión de la obra.

Los TXT conservan las grafías, las abreviaturas y la segmentación de las versiones seleccionadas. HTR designa el reconocimiento automático de escritura manuscrita. La extensión indicada en una ficha archivística puede diferir de la que cubre la transcripción. Las referencias a mapas e imágenes describen los testimonios consultados y no implican que el corpus incluya reproducciones.

## Cómo interpretar el inventario

Las rutas parten de la raíz del repositorio. Las celdas vacías indican que el inventario no proporciona ese dato. El campo de fecha conserva la precisión de la fuente, incluidas las fechas aproximadas y los intervalos. Cuando dos testimonios difieren se conservan ambas lecturas. En Tierras, volumen 2782, expediente 23, la ficha consigna 1595 y el encabezado del texto indica 1590.

| Campo | Uso |
|---|---|
| `id` | Identificador estable de la unidad de trabajo. |
| `archivo_repo` | Ruta relativa del TXT dentro del repositorio. |
| `institucion` | Archivo o biblioteca que conserva el testimonio. |
| `fondo_serie` | Ramo, fondo o colección cuando se conoce. |
| `signatura` | Volumen, expediente, manuscrito u otra referencia disponible. |
| `fecha_documento` | Fecha atribuida al documento; puede quedar vacía o con incertidumbre indicada. |
| `fojas` | Foliación del documento cuando consta en el inventario. |
| `titulo_asunto` | Título breve o descripción del contenido. |
| `metodo_version` | Trabajo en Transkribus confirmado por el proyecto y condición de la versión TXT elegida. |
| `transcriptor` | Responsables principales de la transcripción. Las colaboraciones se describen en los [créditos](CREDITOS.md). |
| `observaciones` | Dudas de identificación, fechas, versiones y decisiones de tratamiento. |

## Relación entre transcripciones y anotaciones

El [inventario de anotaciones](anotaciones/inventario_anotaciones.csv) describe cada par formado por un texto y sus anotaciones. Para relacionar ambos inventarios se puede comparar `transcripcion_principal` con `archivo_repo`. Las tres filas sin esa ruta corresponden a fuentes adicionales.

De los catorce pares del AGN y el AGI, solo el expediente 393 de Indios, volumen 6, segunda parte, coincide byte por byte con su transcripción principal. En los demás casos cambian el formato o la lectura del texto. El corpus contiene 53 TXT (42 principales y once asociados a las anotaciones) y siete HTML.

La comprobación de los 16,034 anclajes consistió en localizar cada fragmento en el texto asociado y comparar su contenido con la cadena registrada en el JSON. La coincidencia de los fragmentos permite reproducir su localización. La pertinencia histórica de las etiquetas y la exhaustividad de la anotación requieren criterios de evaluación distintos. La [guía de formatos](anotaciones/ONTOLOGIA_Y_FORMATOS.md) describe las tres leyendas.
