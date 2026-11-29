# Práctica guiada de PHP: Los Santos Online (GTA VI)
Módulo: Implantación de Aplicaciones Web (2º ASIR)
RA5: Generación de web usando PHP
# Enlace al repositorio
https://github.com/mc19862001-wq/app
## Resumen de la práctica

La práctica consiste en hacer una aplicación web pequeña en PHP con la temática de GTA. El usuario escribe el nombre de un personaje, elige una dificultad y un protagonista, y la aplicación le enseña las misiones de esa dificultad, la recompensa de cada una y la recompensa total.

Para hacerla he seguido los 9 pasos del enunciado y después las 5 mejoras. Los archivos están organizados así:

```
app/
├── index.php          formulario principal
├── procesar.php       recibe el formulario por POST, valida y redirige
├── resultados.php     muestra las misiones y el resumen
└── includes/
    ├── header.php     cabecera HTML y estilos
    ├── footer.php     pie de página
    ├── config.php     constantes (CIUDAD, VERSION, MONEDA, ANIO)
    ├── datos.php      arrays con misiones, personajes y dificultades
    └── funciones.php  funciones reutilizables
```

El flujo es el siguiente: en `index.php` se rellena el formulario, los datos van por POST a `procesar.php`, que comprueba que no falte nada y redirige con `header('Location: ...')` a `resultados.php` pasando los datos por GET. Si falta algún campo, vuelve a `index.php` con un mensaje de error.

Para ejecutarla he usado Docker con el `docker-compose.yml` del proyecto (imagen `webdevops/php-nginx-dev:8.3`), con el volumen apuntando a la carpeta `app/`, y VS Code para escribir el código. Se abre en `http://localhost:8080`.

### Capturas del desarrollo

Prueba de `header.php` y `footer.php` con `prueba.php` (Paso 1):

![Prueba de header y footer](imaagenes/cap1-prueba.png)

Formulario en `index.php` (Paso 5):

![Formulario](imaagenes/cap2-index.png)

Página de resultados (Paso 7):

![Resultados](imaagenes/cap3-resultados.png)

Estrellas de dificultad con el bucle `for` (Paso 8):

![Estrellas](imaagenes/cap4-estrellas.png)

## Elementos no realizados

Ninguno. He hecho todos los pasos del enunciado y las 5 mejoras. El archivo `prueba.php` del Paso 1 lo he eliminado al terminar, como decía la práctica.

## Problemas encontrados y su solución

**1. "File not found" al abrir `prueba.php`.**
Al probar el Paso 1 el navegador me daba `File not found.` aunque el contenedor estaba arrancado. Tenía dos fallos a la vez:
- Escribí la URL con doble barra (`localhost:8080//prueba.php`). La solución fue usar una sola barra: `localhost:8080/prueba.php`.
- Los archivos estaban en una carpeta que no era la que monta Docker. `index.php`, `procesar.php` y `resultados.php` estaban fuera de `app/` y `prueba.php` estaba dentro de `includes/`. Los moví a la carpeta que usa el volumen del `docker-compose.yml`, con `prueba.php` en la raíz de `app/` y la carpeta `includes/` al lado. Después ya cargó bien.

**2. Rutas de los `include`.**
Relacionado con lo anterior: como los `include` usan rutas relativas (`includes/header.php`), si el archivo que los llama no está en la carpeta correcta, PHP no encuentra los archivos. Me di cuenta de que `prueba.php` tenía que estar al mismo nivel que la carpeta `includes/`, no dentro.

**3. Cuidado con las comas en los arrays.**
Al añadir el nuevo personaje en `datos.php` (mejora 2) tuve que acordarme de poner la coma al final de la línea anterior, porque si no PHP da error de sintaxis y el formulario no carga.

## Mejoras realizadas

**Mejora 1: función `generarEstrellas($dificultad)`.**
Moví el bucle `for` del Paso 8 a una función en `funciones.php` que devuelve una cadena con las estrellas, en vez de hacer `echo` dentro. En `resultados.php` ahora solo hago `echo generarEstrellas($mision['dificultad'])`. El resultado en pantalla es el mismo que antes.

![Mejora 1, código](imaagenes/mejora1.png)
![Mejora 1, comprobación](imaagenes/mejora1-comprobar.png)

**Mejora 2: nuevo personaje.**
Añadí un personaje nuevo al array `$personajes` de `datos.php`. Aparece solo en el desplegable del formulario, porque este se genera con un `foreach` sobre el array, y en resultados se muestra con su nombre completo.

![Mejora 2](imaagenes/mejora2.png)

**Mejora 3: misión más cara.**
Creé la función `obtenerMisionMasCara($misiones)` en `funciones.php`. Recorre las misiones y se queda con la de mayor recompensa. Devuelve `null` si no hay misiones, y en ese caso en resultados no se muestra nada. Se enseña dentro del resumen económico.

![Mejora 3, función](imaagenes/mejora3.png)
![Mejora 3, HTML](imaagenes/mejora3-html.png)
![Mejora 3, resultado](imaagenes/mejora3-resultados.png)

**Mejora 4: campo `comentario`.**
Añadí un campo de texto en `index.php` y lo recojo en `procesar.php` con `trim()`. Es opcional y está limitado a 200 caracteres; si se pasa, vuelve al formulario con un mensaje de error. Se pasa a `resultados.php` por GET y allí se muestra escapado con `htmlspecialchars()`. Probé a escribir etiquetas HTML y se ven como texto normal.

![Mejora 4, formulario](imaagenes/mejora4.png)
![Mejora 4, parte 2](imaagenes/mejora4-1.png)
![Mejora 4, resultado](imaagenes/mejora4-resultado.png)

**Mejora 5: ordenar con `usort()`.**
Antes de mostrar las misiones las ordeno por recompensa de mayor a menor usando `usort()` con una función de comparación y el operador `<=>`.

![Mejora 5](imaagenes/mejora5.png)

## Elementos destacables del desarrollo

- **Organización modular:** el código está separado en datos, configuración, funciones y plantillas, así que el HTML de cabecera y pie no se repite en cada página.
- **Seguridad básica:** todo lo que escribe el usuario se escapa con `htmlspecialchars()` al mostrarlo. Probé con `<script>alert('hackeado')</script>` como nombre y se ve como texto plano.
- **Validación:** `procesar.php` comprueba que no haya campos vacíos y usa `trim()` para que no valgan nombres con solo espacios. Además el comentario tiene un límite de longitud.
- **`require_once` e `include`:** uso `require_once` para `config.php`, porque sin las constantes la aplicación no tiene sentido y no conviene definirlas dos veces, e `include` para las plantillas.
- **Funciones con tipos:** las funciones declaran el tipo de los parámetros y de lo que devuelven, y `obtenerMisionMasCara` devuelve `?array` para poder devolver `null`.
- **Redirección con `http_build_query()`:** construye la cadena de la URL con los caracteres especiales ya codificados.

## Conclusiones personales

Con esta práctica me ha quedado más claro cómo se organiza una aplicación PHP pequeña y cómo viaja la información entre páginas (POST al procesar, GET en los resultados). También he entendido mejor la diferencia entre `include` y `require_once`, que antes no la tenía clara.

Lo que más tiempo me llevó fue el problema de las rutas con Docker, y me sirvió para fijarme en que la carpeta que monta el contenedor tiene que coincidir con la estructura del proyecto. Las mejoras me han parecido útiles para practicar funciones propias, validación y ordenación de arrays.

Si tuviera que seguir ampliándola, guardaría los datos en una base de datos en vez de en arrays y pasaría los datos entre páginas con sesiones en lugar de por la URL.