# Laboratorio 10: Consumo de APIs con Fetch y Async/Await

## Descripción

Este proyecto corresponde al Laboratorio N.° 10 del curso de Diseño de Interfaces de Programación Avanzado.

El objetivo es aprender a consumir una API REST utilizando JavaScript, mediante `fetch()`, `.then()`, `async/await` y el manejo de errores con `try/catch`.

Se utiliza la API pública JSONPlaceholder para obtener información de usuarios y publicaciones en formato JSON.

## Objetivos de aprendizaje

- Comprender qué es una API REST.
- Realizar peticiones HTTP utilizando `fetch()`.
- Procesar respuestas en formato JSON.
- Utilizar promesas con `.then()` y `.catch()`.
- Trabajar con funciones asíncronas mediante `async/await`.
- Controlar errores utilizando `try/catch`.
- Mostrar información obtenida de una API en una página HTML.

## Tecnologías utilizadas

- HTML5
- JavaScript
- API REST
- JSON
- Visual Studio Code
- Live Server
- Git y GitHub

## Estructura del proyecto

```text
lab10-fetch/
│
├── README.md
│
└── tarea/
    ├── index.html
    └── js/
        └── app.js
```

## Actividades desarrolladas

### Parte guiada

1. Preparación del proyecto.
2. Conocimiento de una API REST.
3. Peticiones con `fetch()` y `.then()`.
4. Peticiones con `async/await`.
5. Control de errores con `try/catch`.
6. Mostrar los datos de usuarios en la página web.

### Tarea individual

Se desarrolló una página web que obtiene las publicaciones del usuario 1 desde la siguiente dirección:

https://jsonplaceholder.typicode.com/posts?userId=1

La página muestra los títulos de las publicaciones utilizando:

- `fetch()` y `async/await` para obtener los datos.
- `map()` para recorrer las publicaciones.
- `join()` para unir los elementos HTML.
- `innerHTML` para mostrar los resultados en la página.
- `try/catch` para controlar posibles errores.

## Ejecución del proyecto

1. Clonar o descargar el repositorio.
2. Abrir la carpeta `lab10-fetch` en Visual Studio Code.
3. Abrir el archivo `tarea/index.html`.
4. Ejecutar el archivo utilizando la extensión Live Server.
5. Verificar que se muestren las publicaciones obtenidas desde la API.
6. Contar con conexión a internet para consultar los datos.

## API utilizada

**JSONPlaceholder**

https://jsonplaceholder.typicode.com/

Es una API pública de prueba que permite realizar peticiones HTTP y recibir información en formato JSON.

Endpoints utilizados:

- Usuarios: https://jsonplaceholder.typicode.com/users
- Usuario 1: https://jsonplaceholder.typicode.com/users/1
- Publicaciones del usuario 1: https://jsonplaceholder.typicode.com/posts?userId=1

## Manejo de errores

Durante el desarrollo se realizaron pruebas utilizando una dirección incorrecta para comprobar el funcionamiento de `try/catch`.

Se verificó cómo controlar una respuesta de error y cómo mostrar un mensaje cuando no se puede obtener la información solicitada.

## Estado del proyecto

- [x] Estructura inicial creada.
- [x] Consumo de API REST.
- [x] Uso de `fetch()` y `.then()`.
- [x] Uso de `async/await`.
- [x] Manejo de errores con `try/catch`.
- [x] Visualización de publicaciones en HTML.
- [x] Documentación del proyecto con README.

## Autor

- **Estudiante:** JOSE RONALD ALAMA RODRIGUEZ
- **Curso:** Diseño de Interfaces de Programación Avanzado
- **Laboratorio:** N.° 10
- **Tema:** Consumo de APIs con Fetch y Async/Await

## Repositorio en GitHub

El proyecto se encuentra publicado en GitHub:

**[Ver repositorio: Laboratorio 10 - lab10-fetch](https://github.com/alamaronald-maker/lab10-fetch)**

