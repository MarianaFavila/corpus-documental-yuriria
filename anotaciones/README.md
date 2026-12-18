# Corpus anotado de Yuririapúndaro y Michoacán

Esta colección reúne **18 textos y sus archivos de anotaciones**, con un total de **16,034 registros**. **Rodrigo Vega Sánchez** realizó las anotaciones con *GTA Annotator*, desarrollado por el equipo de la Universidad de Lancaster. **Mariana Favila Vázquez** supervisó y verificó las anotaciones. Los [créditos académicos](../CREDITOS.md) recogen los antecedentes metodológicos de este trabajo y la bibliografía de referencia.

La organización se inspira en la documentación de los [corpus anotados del proyecto *Digging into Early Colonial Mexico* (DECM)](https://github.com/patymurrieta/Digging-into-Early-Colonial-Mexico/tree/master/DECM_Corpus/DECM_Machine_Annotated_Corpus), que conserva juntos los textos, los archivos de anotaciones y sus leyendas. Esta selección corresponde a fuentes y exportaciones del Proyecto YURIRIA. Sus categorías, formatos y estados de revisión se describen aquí a partir de los archivos incorporados.

## Contenido y organización

| Carpeta | Fuentes | Texto asociado | Anotaciones | Leyenda | Registros |
|---|---:|---|---|---|---:|
| `AGN/` | 11 | `.txt` | `.ann.json` | `AGN/annotations-legend.json` | 946 |
| `AGI/` | 3 | `.plain.html` | `.ann.json` | `AGI/annotations-legend.json` | 460 |
| `Yuriria_generales/` | 4 | `.plain.html` | 3 `.ann.json` y 1 `.ann.json.gz` | `Yuriria_generales/annotations-legend.json` | 14,628 |
| **Total** | **18** | **18 archivos** | **17 `.ann.json` y 1 `.ann.json.gz`** | **3 leyendas** | **16,034** |

En cada carpeta, el texto y sus anotaciones tienen el mismo nombre base. Por ejemplo, `AGN/AGN_Indios_v006_exp44.txt` se acompaña de `AGN/AGN_Indios_v006_exp44.ann.json`. El par de Ysassy contiene `Yuriria_generales/1649_Demarcación_YSASSY.plain.html` y `Yuriria_generales/1649_Demarcación_YSASSY.ann.json.gz`. La relación de cada par, sus metadatos disponibles y el número de registros aparecen en [`inventario_anotaciones.csv`](inventario_anotaciones.csv). Las leyendas identifican las clases y etiquetas de cada exportación; los detalles de los formatos se explican en [`ONTOLOGIA_Y_FORMATOS.md`](ONTOLOGIA_Y_FORMATOS.md).

Quince textos se vinculan con documentos del [inventario principal](../inventario.csv). Los otros tres se consultan directamente en esta colección. Para cada par, utiliza el TXT o HTML que se indica en el inventario de anotaciones. Una misma fuente puede presentar diferencias de grafía, abreviación o formato entre versiones.

| Texto de `Yuriria_generales/` | Registros | Relación con las 42 transcripciones principales |
|---|---:|---|
| Carta de Baltasar de Covarrubias (1619) | 2,749 | Fuente añadida. |
| Descripción de García de Ávalos (1638) | 578 | Misma obra que BNE, ms. 3047. |
| Relación de Ortega Valdivia (1639) | 1,669 | Fuente añadida. |
| Demarcación de Ysassy (1649) | 9,632 | Fuente añadida. |

## Cómo consultar los archivos

1. Busca la fuente en el [inventario](inventario_anotaciones.csv). Las rutas parten de la raíz del repositorio. Usa `archivo_leyenda` para interpretar los códigos de la exportación.
2. Abre el archivo emparejado en `archivo_anotaciones` y consulta `archivo_leyenda` para interpretar los códigos de clase y campo. Conserva juntos los dos archivos de cada par. Para Ysassy, primero lee o descomprime el `.ann.json.gz` según las instrucciones de abajo.
3. Revisa `formato_exportacion` antes de procesar el contenido JSON. En AGN, el archivo es una **lista** de registros con campos como `text`, `paragraph`, `start`, `end` y `firstEntityCode`; algunos registros también tienen `secondEntityCode`. Tanto en AGI como en la tercera exportación, es un **objeto** con la clave `entities`; cada registro emplea `classId`, `part` y `offsets`. Los identificadores de párrafo aparecen en los archivos `.plain.html`; el TXT del AGN no los marca de la misma manera.

### Cómo recuperar un fragmento

En los TXT del AGN, `s1p2` identifica la segunda línea. Las posiciones empiezan en cero y el límite final queda fuera del fragmento. Este ejemplo se ejecuta desde la raíz del repositorio y recupera el primer registro de Indios, volumen 6, expediente 44.

```python
import json
from pathlib import Path

base = Path("anotaciones/AGN/AGN_Indios_v006_exp44")
lineas = base.with_suffix(".txt").read_text(encoding="utf-8-sig").split("\n")
registros = json.loads(base.with_suffix(".ann.json").read_text(encoding="utf-8-sig"))
registro = registros[0]
indice = int(registro["paragraph"].split("p")[-1]) - 1
fragmento = lineas[indice][registro["start"]:registro["end"]]
assert fragmento == registro["text"]
print(fragmento, registro["firstEntityCode"])
```

En los HTML, localiza el párrafo cuyo atributo `id` corresponde a `part`. Para cada elemento de `offsets`, cuenta los caracteres desde `start` en el texto del párrafo, sin incluir las etiquetas HTML. Conserva espacios y saltos de línea. El número de registros cuenta anotaciones y una misma persona o localidad puede aparecer varias veces.

### Anotaciones comprimidas de Ysassy

El archivo `Yuriria_generales/1649_Demarcación_YSASSY.ann.json.gz` contiene el JSON original comprimido **sin pérdida** para facilitar su carga en GitHub. De los 39 archivos de origen representados en `anotaciones/`, 38 se copiaron byte por byte y este JSON se almacena comprimido. El inventario apunta al archivo `.gz` disponible en el repositorio; la compresión no cambia los **9,632 registros** de este par ni el total de **16,034**.

Para leer los registros directamente con Python, sin crear otra copia:

```python
import gzip
import json

ruta = "anotaciones/Yuriria_generales/1649_Demarcación_YSASSY.ann.json.gz"
with gzip.open(ruta, "rt", encoding="utf-8") as archivo:
    datos = json.load(archivo)
registros = datos["entities"]
```

Para recuperar el archivo original desde la raíz del repositorio y comprobar su identidad:

```bash
gunzip -c 'anotaciones/Yuriria_generales/1649_Demarcación_YSASSY.ann.json.gz' > '1649_Demarcación_YSASSY.ann.json'
shasum -a 256 '1649_Demarcación_YSASSY.ann.json'  # macOS
# En Linux también puedes usar
# sha256sum '1649_Demarcación_YSASSY.ann.json'  # Linux
```

El JSON recuperado tiene **1,337,918 bytes** y SHA-256 **`9ccc3a081c1740f6893e5c2a5ce165e265f085a9bc669aab247035ae8c9b770e`**. La copia recuperada se crea en el directorio actual, sin alterar el archivo comprimido del repositorio. `SHA256SUMS.txt` registra la huella del `.gz` que se distribuye, mientras que la huella anterior corresponde al JSON original.

## Alcance

El esquema de AGN incluye 19 clases de anotación con campos más específicos, entre ellos persona, localización, actividad, movilidad y embarcación. La leyenda de AGI enumera 31 códigos de clase: 19 nombres en español y 12 en inglés. La tercera leyenda, `Yuriria_generales`, define 37 códigos de clase, con 19 nombres en español y 18 en inglés. **Los tres esquemas deben leerse por separado**, incluso cuando los códigos se parecen. La descripción completa se encuentra en `ONTOLOGIA_Y_FORMATOS.md`.

Estos archivos pueden servir para búsquedas temáticas, análisis cualitativos y cuantitativos, minería de textos y análisis geográfico del lenguaje, siempre que se tengan presentes las variantes textuales, las diferencias de formato y el estado de revisión de cada fuente.

## Reutilización de las anotaciones

Las aportaciones originales protegidas del equipo se distribuyen bajo [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es). Al compartirlas, reconoce la anotación semántica de Rodrigo Vega Sánchez y la supervisión y verificación de Mariana Favila Vázquez, identifica la fuente, enlaza la licencia e indica las modificaciones. Las herramientas y los esquemas de terceros conservan sus propias condiciones. Consulta el [alcance de la licencia y los usos comerciales](../DERECHOS_Y_PROCEDENCIA.md).
