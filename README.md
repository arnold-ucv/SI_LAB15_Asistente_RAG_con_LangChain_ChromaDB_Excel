# Asistente RAG con LangChain, ChromaDB y Excel

Prototipo de asistente empresarial de consultas sobre inventario desarrollado en Google Colab utilizando técnicas de Recuperación Aumentada por Generación (**RAG**).

## Tecnologías utilizadas
* **Lenguaje:** Python 3.13
* **Procesamiento tabular:** Pandas & OpenPyXL
* **Orquestación RAG:** LangChain (`langchain-core`, `langchain-chroma`, `langchain-huggingface`, `langchain-google-genai`)
* **Embeddings:** Sentence Transformers (`paraphrase-multilingual-MiniLM-L12-v2`)
* **Base de datos vectorial:** ChromaDB
* **Modelo generativo (LLM):** Google Gemini (`gemini-3.5-flash-lite` / `gemini-2.5-flash`)

## Estructura del repositorio
* `LAB_RAG_Excel_VILLANUEVA_HUAMANI_ARNOLD.ipynb`: Notebook principal con la ingesta de datos, indexación vectorial, pruebas comparativas y validación estructurada.
* `inventario_rag.xlsx`: Catálogo sintético de 20 productos de *Comercial Andina S.A.C.* utilizado como fuente de datos.

## Ejecución
1. Abrir el archivo `.ipynb` en Google Colab.
2. Ejecutar las celdas secuencialmente desde la instalación de dependencias.
3. Ingresar una clave válida de **Google AI Studio** cuando el sistema la solicite mediante `getpass`.
