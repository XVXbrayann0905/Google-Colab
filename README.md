# Google-Colab

##Este código implementa un sistema básico de RAG (Retrieval-Augmented Generation) usando modelos de lenguaje y búsqueda semántica.

 ###¿Qué hace el código?

Instala librerías necesarias
Incluye herramientas como LangChain, Transformers y FAISS.

Procesa documentos
Divide textos en fragmentos pequeños para facilitar la búsqueda.

Crea embeddings
Convierte el texto en vectores numéricos usando modelos de Hugging Face.

Almacena en FAISS
Guarda los vectores para realizar búsquedas semánticas rápidas.

Carga un modelo de lenguaje
Usa TinyLlama para generar respuestas.

Implementa RAG

Busca los textos más relevantes según la pregunta.

Construye un prompt con ese contexto.

Genera una respuesta basada únicamente en esa información.

Interfaz interactiva
Usa ipywidgets para permitir al usuario hacer preguntas y ver respuestas en tiempo real.

<img width="1040" height="300" alt="image" src="https://github.com/user-attachments/assets/c0725205-25bf-4b97-b4c9-4d13fed40160" />
