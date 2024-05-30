Para hacer uso de los servicios de AWS implementados en este proyecto se requiere de una **Clave de acceso** y de una **Clave de acceso secreta**. En caso de saber sus credenciales diríjase al apartado [Configurar Credenciales en el Proyecto](#Configurar-Credenciales-en-el-Proyecto). A continuación se presenta el paso a paso para crear una cuenta en Amazon Web Services y generar una clave de acceso.

### Crear Cuenta de Amazon 
Ingrese al siguiente [tutorial](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html) de AWS y siga las instrucciones.

### Crear Clave de Acceso
Una vez creada una cuenta personal en AWS:
1. En la parte superior derecha, donde se encuentra su usuario, despliegue el menú desplegable
2. Acceda a la sección **Credenciales de seguridad**
3. Descienda al apartado **Claves de acceso**
4. Dé clic en el botón **Crear clave de acceso**
5. Acepte el checkbox de la pregunta **¿Desea continuar con la creación de la clave de acceso?**
6. Haga clic en el botón **Crear clave de acceso**
> Para este punto, tenga presente que la clave de acceso secreta no podrá ser accedida nuevamente. La página le redireccionará hacia una nueva vista donde se muestran los detalles de su nueva **Clave de acceso**
7. Bajo el subtítulo **Clave de acceso secreta** dé clic en el texto **Mostrar**
8. Guarde su clave secreta en un espacio seguro, recuerde que no podrá volver a verla una vez salga esa página en su navegador
9. Guarde su clave de acceso en un espacio seguro

### Configurar Credenciales en el Proyecto
Una vez completado el paso a paso para crear su clave de acceso:
1. En el proyecto, diríjase al archivo TextToSpeech.cs (\Assets\Scripts\TextToSpeech.cs), ubique la variable *credentials*

   <img alt="codigo" width="700" src="https://github.com/2024-10-XR-Thesis/.github/assets/69609680/3b3aca91-8471-4474-bf39-a414d7614a80">

2. Reemplace los valores marcados por comillas dobles por sus credenciales AWS
3. Guarde los cambios realizados en el archivo

---

Recuerde, si olvida realizar la configuración de estas credenciales en el proyecto no podrá hacer uso de los servicios de AWS Polly por lo cual no será posible escuchar los diálogos de Anya en el proyecto.
