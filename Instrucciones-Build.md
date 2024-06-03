Antes de crear la build del proyecto debes verificar las siguientes configuraciones:

### Plataforma 
1. Ingresa a la carpeta donde descargaste el proyecto.

2. Crea una nueva carpeta con el nombre Builds, esta carpeta la usarás más adelante para almacenar la Build creada.

3. Abre el proyecto clonado en Unity.

4. En el menú, la sección File ingresa a Build settings:

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/b4b451a5-dc7b-45f2-a9b3-481ab0071443)

Las configuraciones en la ventana emergente deberían verse de la siguiente manera:

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/49e3f9b7-d918-4a95-997d-ff2f2ca66c2b)

5. En el menú, la sección de Edit ingresa a Project settings:

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/c9e17cf9-c879-4b6c-bfd1-25321999c124)

En el menú de la izquierda busca el apartado Project Validation:

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/1719ec48-cc84-4ed1-9ab2-7d87c58e370f)

En este menú será necesario verificar que no haya ningún issue que necesita ser corregido, para esto se puede presionar el botón Fix All

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/bc8f7994-e995-4789-80bd-eb72defa26e4)

Con esto se corregirán todos los issues que necesitaban atención.

5. Ingrese nuevamente a la sección File, Build settings y oorime el botón Build

![image](https://github.com/2024-10-XR-Thesis/.github/assets/69652025/e5c49de0-a8cc-4a5a-8586-d5b63624bc30)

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



