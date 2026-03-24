# Archivos Desclasificados SIDE durante el Proceso de Reorganización Nacional

Este repositorio contiene una transformación del documento publicado publicado por la SIDE que abarca una desclasificación de documentos secretos de la última dictadura militar argentina, autodenominada Proceso de Reorganización Nacional.

El crudo de la información se puede descargar desde [este link](https://www.argentina.gob.ar/sites/default/files/inteligencia/documentos.pdf).

Dicho documento no se incluye en el repositorio por ser muy pesado. Es un archivo PDF que consta de 987 páginas, cada una es una imagen de un escaneo de un documento físico por lo que pesa unos 500MB.

En este repositorio también hay dos documentos generados a partir del corpus de datos: REPORTE.md y DIAGRAMA.md. Estos documentos fueron generados con agentes de IA y un servidor MCP que permitía a los agentes explorar los datos. Ambos documentos fueron hechos con IA en una sesión de 90 minutos sin intervención humana en la cual los agentes formulaban preguntas al servidor MCP y debatían sobre qué escribir en el reporte. El único prompt humano fue el siguiente:

>El repositorio actual es un trabajo de informatización de documentos desclasificados de la SIDE por el 50 aniversario del último golpe de estado de Argentina. La SIDE desclasifico documentos pero en formato PDF y escaneados (es decir, no hay texto legible). En este repositorio se informatizó todo el trabajo a través de OCR e IA. Tenés acceso a esta información a través del MCP server "dictadura". Mi objetivo es publicar la información más relevante en estos documentos. Estos documentos indican dependencias de la SIDE, como funcionaban, cuales eran sus tareas, sus visiones ideológicas, cómo clasificaban distintos partidos políticos; etc. La extracción de los documentos en su mejor forma está en @documentos_chunks_gpt5mini\ . El servidor MCP permite hacer preguntas a un modelo LLM enriquecidas con graphrag y busqueda por keywords. Necesito que investigues estos documentos usando el servidor MCP y las herramientas que tengas a tu disposició y armes un REPORTE.md en este repositorio. Este reporte tiene que contener tus principales hallazgos sobre estos documentos. Debe ser preferiblemente extenso y con información detallada, indicando fuentes cuando sea requerido. Podes hacer repetidas request al servidor MCP y analizar la respuesta, los nodos del grafo y los archivos para generar nuevas repreguntas y seguir explorando la base de conocimiento. Toma el tiempo necesario.

## Propósito

El documento publicado por la SIDE es particularmente dificil de informatizar, esto es automatizar la recolección de información del mismo. Esto se debe a que fue publicado como imagenes de escaneos, por lo que no hay texto en el documento que sea legible por una computadora. Es necesario entonces hacer un proceso de Reconocimiento Óptico de Caracteres (OCR) para extraer este texto. 

El OCR sólo no basta puesto que suele incluir mucho ruido y muchos de estos documentos están escritos a mano o mecanografiados con sellos por encima. Los métodos de OCR más deterministicos suelen detectar erroneamente este tipo de documentos y los métodos de OCR por LLMs visuales pueden contener alucinaciones, por lo que es necesario limpiar el texto extraido.

El texto extraido tampoco es fácil de buscar en sí mismo, puesto que está en lenguaje natural. Es necesario hacer una 2da extracción con tecnicas de NLP para obtener entidades relevantes y sus relaciones entre ellas. De esta manera crear una base de datos que permita su busqueda automatizada.

Finalmente es necesario, por el lenguaje natural utilizado en estas comunicaciones, generar indices semánticos del texto de forma que se puedan ejectuar busquedas en lenguaje natural sobre el corpus de documentos.

Este dataset es utilizado en [Chatbot Archivo SIDE](https://side.mruizdiaz.dev/)

## Resultado

Este repositorio contiene 3 carpetas:

### `raw/`

Contiene el resultado crudo del procesamiento del PDF original:

- `documentos.pdf` — El PDF original de 987 páginas con los documentos escaneados (~500MB, ignorado por `.gitignore`). Se puede descargar desde [este link](https://www.argentina.gob.ar/sites/default/files/inteligencia/documentos.pdf).
- `documentos.txt` — El texto extraído del PDF mediante OCR (~3.8MB).

### `documentos_chunks_gpt5mini/`

Contiene 329 archivos de texto resultantes de dividir el texto extraído en chunks de 3 páginas cada uno. Cada archivo agrupa 3 páginas consecutivas del documento original y contiene el texto limpiado y corregido mediante GPT.

El formato de nombre es `chunk_XXXXX_YYYYY.txt` donde `XXXXX` es la página inicial e `YYYYY` la página final del chunk. Los archivos cubren las 987 páginas del documento (desde `chunk_00001_00003.txt` hasta `chunk_00985_00987.txt`).

### `storage/`

Contiene los índices generados por [LlamaIndex](https://www.llamaindex.ai/) para permitir búsquedas semánticas sobre el corpus de documentos:

- `docstore.json` — Almacén de documentos con hashes de cada chunk procesado (~1MB).
- `index_store.json` — Metadatos del índice.
- `default__vector_store.json` — Índice vectorial (embeddings) para búsqueda semántica (~35MB).
- `property_graph_store.json` — Grafo de propiedades con entidades y relaciones extraídas de los documentos (~6.4MB).
- `graph_store.json` — Almacén de grafo (vacío).
- `image__vector_store.json` — Índice vectorial de imágenes (vacío).
- `processed_docs.json` — Lista de chunks procesados.

## Uso

Para consumir el índice y realizar búsquedas semánticas sobre los documentos, se puede usar [LlamaIndex](https://www.llamaindex.ai/) con un LLM y modelo de embeddings local (por ejemplo, vía [Ollama](https://ollama.com/)):

```bash
pip install llama-index llama-index-llms-ollama llama-index-embeddings-ollama
```

```python
from llama_index.core import Settings, StorageContext, load_index_from_storage
from llama_index.embeddings.ollama import OllamaEmbedding
from llama_index.llms.ollama import Ollama

# Configurar LLM y modelo de embeddings (deben coincidir con los usados al generar el índice)
Settings.llm = Ollama(model="phi4", temperature=0.3, base_url="http://localhost:11434")
Settings.embed_model = OllamaEmbedding(model_name="nomic-embed-text", base_url="http://localhost:11434")

# Cargar el índice desde el directorio storage/
storage_context = StorageContext.from_defaults(persist_dir="storage")
index = load_index_from_storage(storage_context)

# Crear un query engine y hacer una consulta
query_engine = index.as_query_engine()
response = query_engine.query("¿Qué documentos mencionan a la SIDE en 1976?")
print(response)
```

> **Nota:** Es necesario tener Ollama corriendo localmente con los modelos `phi4` y `nomic-embed-text` descargados. Los modelos deben coincidir con los utilizados para generar los embeddings del índice.

> **Nota:** El modelo para embeddings que se utilizó para el grafo en ./storage fue `nomic-embed-text`. Es **obligatorio** usar el mismo modelo para buscar en el grafo. Si se usa otro, las busquedas no tendrán sentido. El modelo `phi4` sí puede ser distinto, este sólo se usa para generar respuestas.

## Fabricación del dataset

El código fuente se subirá en esta semana, pero en resumen el pipeline fue el siguiente

1. Separar el PDF original en N PDFs de 3 páginas cada uno
1. Enviar los sub-pdfs a GPT5-Mini en Azure Foundry con un prompt para obtener la transcripción del mismo
1. Usar LLamaIndex con GPT5-Mini en Azure + `nomic-embed-text` en Ollama para encontrar las relaciones entre entidades en el texto y armar el grafo.

### Alternativa local

También se fabricó un segundo dataset pero fue de muy menor calidad y prácticamente inservible. Este 2do dataset se generó de forma local con el siguiente procedimiento

1. Separar el PDF original en N PDFs de 3 páginas cada uno
1. Hacer OCR sobre cada PDF usando `DeepSeek-OCR2` de forma local
1. Ejecutar un script deduplicador para eliminar substrings que se repitan más de N veces consecutivas, con el objetivo de eliminar alucinaciones de DeepSeek
1. Ejecutar un script que limpie los artefactos y errores ortograficos del OCR usando Llama3.1
1. Crear el grafo con LLamaIndex usando `phi4` y `nomic-embed-text` en Ollama
1. Ejecutar un script que mergee nodos homonimos cuya unica diferencia sea el casing, tilde u orden de palabras
1. Manualmente reprocesar paginas del PDF que generaron una cantidad absurda de nodos, principalmente por alucinaciones

El dataset final seguía siendo muy ruidoso con relaciones espúreas, así que se decidió no subirlo a este repo. En cualquier caso, el código fuente será publicado más adelante.

La razón de la baja calidad del dataset se debe principalmente a la cuantización de los modelos utilizados para que puedan correr en 24GB de vram, que es el hardware con el que se disponía localmente. Es posible que estos mismos modelos no quantizados logren un mejor resultado.
