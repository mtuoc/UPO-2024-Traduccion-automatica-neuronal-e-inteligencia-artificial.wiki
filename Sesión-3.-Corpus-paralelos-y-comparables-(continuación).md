## 1. Alineación de múltiples archivos de texto

Vamos a realizar esta alineación con ell programa [MTUOC-autoaligner-hunalig](https://github.com/mtuoc/MTUOC-aligner/releases/download/20250206/MTUOC-autoaligner-hunalign-WIN.zip), que realiza de manera automática las siguientes acciones típicas de la alineación de archivos de texto (la conversión del formato original a texto se puede realizar con los programas que se encuentran en el repositorio [MTUOC-any2text](https://github.com/mtuoc/MTUOC-any2text):

* segmentación
* alineación automática (con hunalign)
* selección de los segmentos

Vamos a utilizar este programa para alinear los textos que hay en [2023-en-txt.zip](https://github.com/mtuoc/UPO-2024-Traduccion-automatica-neuronal-e-inteligencia-artificial/blob/main/sesion_3/2023-txt-en.zip) y [2023-es-txt.zip](https://github.com/mtuoc/UPO-2024-Traduccion-automatica-neuronal-e-inteligencia-artificial/blob/main/sesion_3/2023-txt-es.zip).

Una vez alineados será interesante eliminar los repetidos. Esto se puede hacer en el terminal de linux (si la alineación se llama alineacion-en-es.txt):

```cat alineacion-en-es.txt | sort | uniq | shuf > alineacion-uniq-en-es.txt```

También lo podemos hacer desde Windows con un programa que tiene una interfaz gráfica sencilla: [MTUOC-deduplicator](https://github.com/mtuoc/MTUOC-deduplicator/releases/tag/v.20250206)

## 2. Limpieza de corpus

### 2.1. Introducción

Tanto si hemos obtenido un corpus paralelo de Internet como si lo hemos creado nosotros mismos será altamente recomendable realizar algunas operaciones de limpieza del corpus.  Los corpus paralelos pueden presentar diversos problemas:

* Presencia de caracteres representados por su entidad html/xml. Por ejemplo, nos podemos encontrar con algunos " o á junto con algunos casos del caracter correspondiente en el corpus.
* Segmentos vacíos en alguna de las lenguas.
* Segmentos en lenguas diferentes de las requeridas.
* Segmentos con un percentage alto de expresiones numéricas.
* Segmentos con etiquetas XML. Normalmente se entrenan los sistemas con corpus donde se han eliminado estas etiquetas.
* Errores de codificación de caracteres.
* Segmentos con caracteres no imprimibles.

y un largo etc.

Además, también es posible que incluso siendo el segmento de partida en la lengua de partida y el de llegada en la lengua de llegada, estos realmente no sean equivalentes de traducción.

Esta semana aprenderemos a realizar diversas operaciones de limpieza en corpus paralelos.

### 2.2. Lectura recomendada

Esta semana os propongo la lectura de dos artículos sobre herramientas que realizan operaciones similares a las que utilizaremos nosotros durante esta semana:

[Ramírez‐Sánchez, G., Zaragoza-Bernabeu, J., Bañón, M., & Ortiz-Rojas, S. (2020, November). Bifixer and bicleaner: two open-source tools to clean your parallel data. In Proceedings of the 22nd Annual Conference of the European Association for Machine Translation (pp. 291-298).](https://aclanthology.org/2020.eamt-1.31/)

[Zaragoza-Bernabeu, J., Ramírez‐Sánchez, G., Bañón, M., & Ortiz-Rojas, S. (2022, June). Bicleaner AI: Bicleaner goes neural. In Proceedings of the Thirteenth Language Resources and Evaluation Conference (pp. 824-831).](https://aclanthology.org/2022.lrec-1.87/)

### 2.3. Limpieza de corpus

En el conjunto de herramientas del proyecto MTUOC disponemos de [MTUOC-clean-parallel-corpus](https://github.com/mtuoc/MTUOC-clean-parallel-corpus). Existe una versión ejecutable para Windows que dispone de una interfaz gráfica: [MTUOC-clean-parallel-corpus.exe](https://github.com/mtuoc/MTUOC-clean-parallel-corpus/releases/download/v.20250206/MTUOC-clean-parallel-corpus.exe) 

Este programa tiene una gran cantidad de opciones diferentes que se pueden configurar fácilmente mediante un archivo yaml.

## 3. Creación de corpus a partir de webs

[https://github.com/mtuoc/MTUOC-web-downloader/releases/tag/v.20250206](https://github.com/mtuoc/MTUOC-web-downloader/releases/tag/v.20250206)