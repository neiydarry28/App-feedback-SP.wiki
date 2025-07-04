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
Instale el webpart en su SharePoint Online
El empaquetado .zip debe descomprimirlo y obtendrá "app-feedback-v1.sppkg" que finalmente debe instalar.
[Descargar aquí empaquetado SharePoint](https://github.com/neiydarry28/App-feedback-SP/blob/main/app-feedback-v1.zip)

***

[Pasos de instalación de Aplicación SharePoint - Material oficial Microsoft](https://learn.microsoft.com/es-es/sharepoint/dev/spfx/web-parts/get-started/serve-your-web-part-in-a-sharepoint-page#add-the-helloworld-web-part-to-modern-page)

![image](https://github.com/user-attachments/assets/43627aeb-2a0b-404f-8568-33529849308b)

# Paso 4
Instale el WebPart e indique las propiedades para su buen funcionamiento, estas propiedades son obligatorias, los campos claves son nombre de lista y nombre de grupo.
![image](https://github.com/user-attachments/assets/ef234d9e-6e27-4d10-bf1f-07a8b9e7c978)

# Paso 5
Desde Azure configure el servicio de **AI Lenguage**, luego cree una conexion en Power Platform, esta conexion sera utilizada en el flujo de Power Automate.
![image](https://github.com/user-attachments/assets/ae97b0ce-06b8-4da1-89fd-a7083b171c4c)

![image](https://github.com/user-attachments/assets/85433040-09c4-4742-ac98-a166becdf436)

# Paso 6
Descargue el .zip de la solución Power Platform, en esta solución se encuentra el flujo de Power Automate que se conecta con el servicio congnitivo de Azure. 
[Presione aquí para descargar Solución Power Platform](https://github.com/neiydarry28/App-feedback-SP/blob/main/AppFeedbackWebPart_1_0_0_1.zip)

* Esta solución usted debe importar en su entorno de Power Platform donde creo la conexión de AI.
* Luego de ser importada, usted podrá ver todos los elementos de la solución
![image](https://github.com/user-attachments/assets/7c1ce4cb-b106-498c-82ec-018e5aae7a07)
Configure las referencias de conexión
![image](https://github.com/user-attachments/assets/ab1a0ec2-26cb-4834-9199-8a03c184e52d)

Y configure las dos variables de entorno para el sitio de SharePoint donde tiene instalado el webpart y la lista de sharepoint donde se registran los comentarios. **Estas variables son utilizadas por el flujo de Power Automate.**

![image](https://github.com/user-attachments/assets/5973a4cc-9778-4392-a573-6366871e4b9c)

# Paso 7:
### Valide los permisos de los usuario en SharePoint y en la lista de SharePoint, los usuario que registran comentario deben tener permisos sobre la lista de SharePoint.

### Pruebe registrando comentarios desde el WebPart.
![image](https://github.com/user-attachments/assets/f243e153-30d5-45d4-8af4-c4d4e80a05df)

### Valide que el flujo de Power Automate funciona correctamente.

![image](https://github.com/user-attachments/assets/cc93a9ec-be00-4b93-b58d-7a83f1dc0912)



