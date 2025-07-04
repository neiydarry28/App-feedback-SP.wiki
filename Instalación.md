# Paso 1
Cree una lista de SharePoint para registrar los comentarios y los datos que arroja el modelo de IA, nombre sugerido: **FeedbackApplication**

### Campos requeridos en la lista de SharePoint
La lista debe contener al menos los siguientes campos:
* Title (Título del comentario)
* Comment (Texto del comentario)
* Sentiment (Resultado de análisis de sentimiento por Azure AI Language)
* KeyPhrases (Frases clave extraídas por Azure AI Language)

![image](https://github.com/user-attachments/assets/fb22cafa-d80b-454f-896b-9cd867be5b72)

# Paso 2
Cree un grupo de usuario para el personal que va a ver las opciones de IA en el Webpart.
El WebPart muestra diferentes vistas según la pertenencia del usuario a un grupo de SharePoint (configurable desde el panel de propiedades):
* Usuarios comunes: Solo pueden ver "Inicio" y "Enviar Comentario".
* Miembros del grupo analista: Acceso adicional a "Consultar Comentarios" y "Dashboard".
La comprobación de pertenencia al grupo es robusta y compara el loginName del usuario.
**Agregue en el grupo las personas que tendrán a Acceso adicional a "Consultar Comentarios" y "Dashboard".**
![image](https://github.com/user-attachments/assets/c0d7fd23-4548-4a25-909b-98be20adcf85)

# Paso 3
### Instale el webpart en su SharePoint Online
[Pasos de instalación de Aplicación SharePoint - Material ofical Micrsoft](https://learn.microsoft.com/es-es/sharepoint/dev/spfx/web-parts/get-started/serve-your-web-part-in-a-sharepoint-page#add-the-helloworld-web-part-to-modern-page)

![image](https://github.com/user-attachments/assets/43627aeb-2a0b-404f-8568-33529849308b)


