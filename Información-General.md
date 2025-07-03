# App Feedback WebPart SPFx

### Este WebPart avanzado para SharePoint Online, desarrollado con SPFx, permite recolectar, consultar y analizar comentarios de usuarios sobre eventos u otros procesos. Es modular, profesional, reutilizable y fácil de configurar para otros proyectos similares.

![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app3.png)

# Beneficios y áreas de aplicación
### Beneficios:
* Permite obtener feedback estructurado y analizado automáticamente.
* Facilita la toma de decisiones basada en datos y sentimientos reales de los usuarios.
* Modularidad y facilidad de reutilización en otros proyectos.
* Integración nativa con herramientas de Microsoft 365 y Azure.
### Áreas de aplicación:
* Eventos corporativos, capacitaciones, encuestas de satisfacción, gestión de incidencias, mejora continua, etc.

# ¿Cómo funciona?

* Los usuarios pueden enviar comentarios a una lista de SharePoint mediante un formulario integrado en el WebPart.
* Un flujo de Power Automate se activa automáticamente al registrar un nuevo comentario en la lista.
## El flujo utiliza Azure Cognitive Services (Azure AI Language) para:
* Analizar el sentimiento del comentario (positivo, negativo, neutral, mixto).
* Extraer frases clave (Key Phrase Extraction) del comentario.
* El flujo actualiza el registro en la lista de SharePoint con los resultados de IA.
* El WebPart consulta la lista y muestra los comentarios, sentimientos y frases clave, permitiendo análisis visuales y filtrado.

![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app2.png)
![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app3.png)
![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app4.png)
![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app5.png)
![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app6.png)
![](https://github.com/neiydarry28/App-feedback-SP/blob/main/app7.png)

# Funcionalidad de registro y consulta
* Registro: El formulario del WebPart guarda los comentarios directamente en la lista de SharePoint.
* Consulta: Los analistas pueden ver todos los comentarios, filtrarlos por sentimiento y analizar frases clave.

# Campos requeridos en la lista de SharePoint
### La lista debe contener al menos los siguientes campos:

* Title (Título del comentario)
* Comment (Texto del comentario)
* CreatedBy (Usuario que registró)
* Created (Fecha de registro)
* Sentiment (Resultado de análisis de sentimiento por Azure AI Language)
* KeyPhrases (Frases clave extraídas por Azure AI Language)
* (Opcional) Otros campos personalizados según necesidades del proyecto

# Bilingüismo
### Todo el WebPart, incluidos textos, panel de propiedades y descripciones de gráficos, está disponible en español e inglés.


