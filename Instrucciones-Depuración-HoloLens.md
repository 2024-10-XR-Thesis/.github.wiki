Luego de haber realizado la Buid en el paso anterior procederemos a depurar esta build y exportarla a las HoloLens 2 para ejecutar la aplicación desde las gafas.

### Depurar
1. Dentro de la carpeta Builds creada en pasos anteriores debe haber un archivo similar al que se muestra a continuación:

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/5240e8e7-b8c4-4ef5-b4af-891e70bbab9b)

2. Abra este archivo usando Visual Studio

3. Ingrese una contraseña que cumpla con los parámetros sugeridos
4. Verifique su correo electrónico (clic en el botón **Abrir correo**)
5. Ingrese al correo que envía OpenAI y de clic en el botón **Verificar la dirección de correo electrónico**
6. Ingrese los datos que le pide OpenAI

### Acceder a las Credenciales
Una vez haya ingresado a su cuenta de OpenAI
1. En la parte superior ingrese a **Configuración**
2. Bajo el subtítulo **Organization ID** encontrará el código de su organización. Guárdelo en un lugar seguro
3. Ingrese a **Mi pefril** desde el menú de la izquierda (botón al comienzo de la lista)
4. Ingrese al apartado **User API keys**
5. Desde aquí podrá ver su API key

En caso de no contar con un API Key, o de no conocer una existente, siga los pasos para [Crear un API Key en OpenAI](#Crear-un-API-Key-en-OpenAI)

### Crear un API Key en OpenAI

1. Ingrese al detalle de su perfil (En la parte superior derecha dé clck a su foto de perfil, dé clic al botón **Your Profile**)
2. Ingrese al apartado **User API Keys**
3. Verifique su número de teléfono (si aún no lo ha hecho)
4. Dé click en el botón **+ Create new secret key"
5. Ingrese un nombre para la llave y dé clic en **Create secret key**
> Para este punto, tenga presente que la clave de acceso secreta no podrá ser accedida nuevamente.
6. Copie y guarde la llave secreta un un lugar seguro

### Configurar las Credenciales para el Proyecto
Al tener conocer sus credenciales, realice los siguientes pasos para configurarlas en su computador
> Nota: No es posible manejarlo en un computador Mac.
1. Abra un explorador de archivos
2. Diríjase a la carpeta del proyecto
3. Entre a la dirección \Library\PackageCache\com.srcnalt.openai-unity@f7f501c076\Runtime
3. Abra el archivo Configuration
![OpenAI](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/c70216aa-8d9b-4e57-94e2-981bccbce3d9)

4. Remplace los valores marcados por comillas dobles con sus API Key creada y su Organization ID
5. Guarde los cambios realizados en el archivo


---
Recuerde, si olvida realizar la configuración de estas credenciales en el proyecto no podrá hacer uso de los servicios de OpenAI por lo que el proyecto no podrá realizar peticiones y no se generarán las preguntas, no se calificaran respuestas y no se enunciará ningún texto.



