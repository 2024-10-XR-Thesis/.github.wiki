Con el propósito de hacer peticiones al API de OpenAI se deben [configurar las credenciales](#Configurar-las-Credenciales-para-el-Proyecto) (API Key, Organization) de manera local. Siga el paso a paso para completar esta configuración.

### Crear cuenta OpenAI
1. Ingrese al siguiente [link](https://auth.openai.com/authorize?issuer=auth0.openai.com&client_id=DRivsnm2Mu42T3KOpqdtwB3NYviHYzwD&audience=https%3A%2F%2Fapi.openai.com%2Fv1&redirect_uri=https%3A%2F%2Fplatform.openai.com%2Fauth%2Fcallback&device_id=f3a60bcb-def9-4174-82c0-a9a70750cc76&screen_hint=signup&max_age=0&scope=openid+profile+email+offline_access&response_type=code&response_mode=query&state=SWt5aG1kTldpU09zeE9JT0xGQUdxMFd6SENZWFFDVjg1SENjT0lOeHU3TQ%3D%3D&nonce=bVEzOVZGdXp0cFdsamtBVWhIYTBfMTFOUkV2b1JVSUh4Q1FmU1lTSGs0Zg%3D%3D&code_challenge=TyzOiaVuu_C1oiW_dfzJXagt6h9t7yGOB6Cwn8Mtd8U&code_challenge_method=S256&auth0Client=eyJuYW1lIjoiYXV0aDAtc3BhLWpzIiwidmVyc2lvbiI6IjEuMjEuMCJ9&flow=control)
2. Digite su correo electrónico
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
2. Vaya a su disco duro
3. Entre a la carpeta Usuarios
4. Ubique la carpeta de su usuario (Puede que deba habilitar la opción de ver documentos ocultos en sus sistema)
5. Cree una carpeta con el nombre ".openai" (incluya el punto y todo el título en minúsculas)
6. Dentro de la carpeta, cree un archivo .json con el título "auth.json"

   ```json
   {
    "api_key":"",
    "organization": ""
   }
   ```

7. Dentro de las comillas dobles ponga los valores de sus credenciales

---
Recuerde, si olvida realizar la configuración de estas credenciales en el proyecto no podrá hacer uso de los servicios de OpenAI por lo que el proyecto no podrá realizar peticiones y no se generarán las preguntas, no se calificaran respuestas y no se enunciará ningún texto.



