# BecAsesor: chatbot RAG de becas y beneficios estudiantiles en Chile

Asistente conversacional que responde preguntas sobre becas, gratuidad y beneficios de educación superior en Chile, basado en información de sitios oficiales de universidades, Mineduc y JUNAEB.

## Cómo funciona

1. **Datos**: corpus de 105 documentos en Markdown obtenidos por web scraping de sitios oficiales (`DATOS_BECAS.zip`).
2. **Chunking**: limpieza (links, HTML) y división por secciones (`##`), con el título del documento como contexto en cada fragmento (618 chunks).
3. **Embeddings**: `intfloat/multilingual-e5-large-instruct` (SentenceTransformers), generados localmente.
4. **Índice vectorial**: FAISS para búsqueda por similitud.
5. **Generación**: Gemini 2.5 Flash responde usando solo el contexto recuperado y cita las fuentes.
6. **Interfaz**: chatbot en Gradio con memoria de la conversación.
7. **Evaluación**: ROUGE-L y cobertura de conceptos clave contra respuestas de referencia.

## Tecnologías

Python · FAISS · SentenceTransformers · Gemini API · Gradio · BeautifulSoup

## Cómo ejecutarlo

1. Abre `RAG_BECAS.ipynb` en Google Colab (se recomienda GPU).
2. Agrega tu API key de Gemini en **Secretos** de Colab con el nombre `GEMINI_API_KEY`.
3. Ejecuta todas las celdas. La base de datos se descarga automáticamente desde este repositorio y la última celda abre el chatbot.

## Ejemplos de preguntas

- ¿Qué es el FUAS?
- ¿Puedo tener gratuidad si el ingreso per cápita en mi casa es de $250.000?
- ¿Qué becas tiene la UDP?

## Fuente de los datos

La información proviene de sitios web públicos de universidades, Mineduc y JUNAEB, recopilada con fines educativos. Puede no estar actualizada: verifica siempre en la fuente oficial.
