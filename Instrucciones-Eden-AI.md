Para poder hacer uso del servicio de detección de objetos de Eden AI, es necesario configurar las credenciales previamente. Para ello, se deben seguir los siguientes pasos:

### Crear cuenta en Eden AI
1. Ingresar al siguiente [link](https://www.edenai.co/).
2. Dar click en el botón que dice _Sign in_
3. Dar clicn en el botón que dice _Sign up_
4. Crear cuenta

### Obtener credenciales
1. Iniciar sesión con la cuenta creada.
2. Dar click en el botón para copiar la api key <img alt="boton copiar" height="15" src="https://github.com/2024-10-XR-Thesis/.github/assets/69609680/8093bcea-a711-47da-9acd-8bb5afa403dd">

<img alt="eden ai" width="800" src="https://github.com/2024-10-XR-Thesis/.github/assets/69609680/14e7eeb5-e362-41eb-8a52-92765731cba5">

### Configurar credenciales en el proyecto
1. Con las credenciales copiadas, ir al archivo api_key.json y cambiar el valor del string vacío al de la llave.

```json
{
   "api_key": ""
}
```
> Nota: Eden AI le regala $1 USD para hacer peticiones de manera gratuita, úselos adecuadamente.

<hr>

Recuerde, si olvida realizar la configuración de estas credenciales, el juego no podrá hacer la detección de objetos y se quedará estancado.