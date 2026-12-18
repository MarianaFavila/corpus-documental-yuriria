# Corpus documental de Yuririapúndaro y Michoacán

[![Licencia CC BY-NC 4.0](https://img.shields.io/badge/Licencia-CC%20BY--NC%204.0-17645A)](DERECHOS_Y_PROCEDENCIA.md)

¿Cómo se repartían las aguas de una acequia? ¿Quiénes podían pescar en una laguna y en qué términos se concedían tierras en sus orillas? Los documentos reunidos aquí permiten seguir estas y otras cuestiones de la historia territorial de Yuririapúndaro y de distintas localidades del obispado de Michoacán durante el periodo novohispano.

El corpus reúne **42 transcripciones principales** y **18 textos con anotaciones**. Quince de los textos anotados corresponden a fuentes representadas en las transcripciones principales. Los otros tres amplían la selección documental.

## Proyecto y edición académica

El corpus es resultado del proyecto *Reconstruyendo el orden territorial novohispano desde las geohumanidades digitales. Análisis geohistórico del paisaje lacustre de Yuririapúndaro (siglos XVI y XVII)*, desarrollado entre 2023 y 2026 con el apoyo del Centro de Investigaciones y Estudios Superiores en Antropología Social (CIESAS). Su preparación acompañó la investigación que dio lugar al libro *Quimera lacustre. Convergencias de agua y tierra en Yuririapúndaro*.

| Responsabilidad | Participantes |
|---|---|
| Edición académica, dirección de la investigación y selección documental | Mariana Favila Vázquez |
| Transcripción y revisión paleográfica | Mariana Favila Vázquez y Francisco Cruz Ríos |
| Colaboración en la transcripción paleográfica | Rodrigo Vega Sánchez |
| Anotación semántica | Rodrigo Vega Sánchez |
| Supervisión y verificación de las anotaciones | Mariana Favila Vázquez |
| Integración y documentación del corpus | Mariana Favila Vázquez |

Consulta los [créditos académicos y agradecimientos](CREDITOS.md), los [antecedentes metodológicos y tecnológicos](CREDITOS.md#antecedentes-metodológicos-y-tecnológicos) y la [bibliografía comentada](CREDITOS.md#bibliografía-metodológica).

## Cómo consultar el corpus

1. Busca un lugar, una persona o un asunto en el [inventario de transcripciones](inventario.csv). La columna `archivo_repo` indica la ruta del texto desde la raíz del repositorio.
2. Si consultas el volumen 13 de Mercedes, localiza primero la pieza en el [índice de las 19 piezas](indice_mercedes_vol13.csv). Las fojas permiten ubicarla dentro de la [transcripción conjunta](transcripciones/AGN/Mercedes/AGN_Mercedes_v0013.txt).
3. Para saber si hay anotaciones, busca la ruta del TXT en la columna `transcripcion_principal` del [inventario de anotaciones](anotaciones/inventario_anotaciones.csv). Abre el texto indicado en `archivo_texto_anotado` junto con su JSON y su leyenda.

Por ejemplo, para estudiar el mandamiento sobre la apertura de la laguna de Yuriria en General de Parte, volumen 63, expediente 262, puedes comparar la [transcripción principal](transcripciones/AGN/General_de_Parte/AGN_GralPte_v063_exp262_HTR.txt) con el [texto anotado](anotaciones/AGN/AGN_GralPte_v063_exp262.txt). Las abreviaturas desarrolladas en esta segunda versión cambian la posición de las palabras. Por eso los [registros de anotación](anotaciones/AGN/AGN_GralPte_v063_exp262.ann.json) se leen sobre el texto que los acompaña.

## Procedencia de las transcripciones principales

| Procedencia | Documentos | Archivos TXT |
|---|---:|---:|
| AGN, Tierras | 12 expedientes | 12 |
| AGN, Indios | 11 expedientes | 11 |
| AGN, General de Parte | 8 expedientes | 8 |
| AGN, Mercedes, volumen 16 | 5 expedientes | 5 |
| AGN, Mercedes, volumen 13 | 19 piezas identificadas en un volumen | 1 TXT conjunto |
| Archivo General de Indias | 3 relaciones agustinas | 3 |
| Archivo Histórico Nacional | 1 carta episcopal | 1 |
| Biblioteca Nacional de España | 1 descripción, ms. 3047 | 1 |
| **Total** | **36 expedientes del AGN, 19 piezas del volumen 13 y 5 fuentes de otros archivos** | **42 TXT** |

La [metodología](METODOLOGIA.md) explica la selección de versiones y los criterios de descripción. La [guía de procedencia](DERECHOS_Y_PROCEDENCIA.md) identifica los archivos y bibliotecas que custodian las fuentes.

## Corpus anotado

Las 16,034 anotaciones se distribuyen entre once expedientes del AGN, tres relaciones del AGI y cuatro textos asociados con la Biblioteca del Palacio Real, la Biblioteca Nacional de España y la Newberry Library. La [guía de consulta](anotaciones/README.md) explica cómo recuperar los fragmentos. Las [tablas de etiquetas](anotaciones/ONTOLOGIA_Y_FORMATOS.md) permiten interpretar los códigos de cada colección.

## Cómo citar

Favila Vázquez, Mariana, ed. 2026. *Corpus documental de Yuririapúndaro y Michoacán*. Transcripciones y revisión paleográfica de Mariana Favila Vázquez y Francisco Cruz Ríos, con la colaboración de Rodrigo Vega Sánchez en la transcripción. Anotaciones semánticas de Rodrigo Vega Sánchez. [GitHub](https://github.com/MarianaFavila/corpus-documental-yuriria).

La [ficha bibliográfica](CITATION.cff) identifica el corpus. Cuando cites una fuente histórica, incluye también la institución, el ramo o colección, la signatura y las fojas correspondientes. Para que otras personas puedan recuperar la misma lectura, indica la ruta del archivo consultado y la versión del repositorio.

## Licencia

Las aportaciones originales protegidas de la edición, incluidas las transcripciones y anotaciones en lo que tienen de original, se distribuyen bajo [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es). Puedes compartirlas y adaptarlas con atribución para fines no comerciales. Los elementos de dominio público y los materiales de terceros quedan fuera de esta licencia.

Consulta el [alcance de la licencia](DERECHOS_Y_PROCEDENCIA.md) y el procedimiento para [solicitar autorización para usos comerciales](DERECHOS_Y_PROCEDENCIA.md#usos-comerciales).

## Integridad de los archivos

[SHA256SUMS.txt](SHA256SUMS.txt) contiene las huellas de todos los archivos salvo la del propio listado. En una copia completa del repositorio, ejecuta `shasum -a 256 -c SHA256SUMS.txt` en macOS o `sha256sum -c SHA256SUMS.txt` en Linux desde el directorio principal.
