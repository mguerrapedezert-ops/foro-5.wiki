# Guía de Instrucciones – Conceptos clave del Módulo

## 1. ¿Quién interviene en el desarrollo de una aplicación?
Participan diseñadores, desarrolladores, analistas y administradores de base de datos. Cada uno aporta una parte del sistema: el diseño visual, la lógica interna, la estructura de datos y las reglas para garantizar integridad y seguridad.

## 2. ¿Qué se desarrolla en una aplicación?

### Se crea una solución compuesta por:

* Arquitectura: organización de capas (UI, lógica, datos).
* Interfaz de usuario: pantallas y navegación.
* Funciones: operaciones que el usuario puede realizar.
* Base de datos: estructura que guarda la información de manera estable.


## 3. ¿Cuándo se aplican estos conceptos?
Desde el inicio del proyecto: primero con wireframes, luego con la arquitectura sugerida por Android (MVVM), y finalmente al implementar almacenamiento de datos con SQLite. Estos elementos se trabajan durante la planificación, el desarrollo y las pruebas.


## 4. ¿Dónde se implementan?

* En el frontend: pantallas, botones, navegación.
* En la lógica interna: viewmodels, controladores, reglas.
* En la capa de datos: base de datos, consultas SQL, repositorios.
* En los wireframes: representación visual de cada pantalla.


## 5. ¿Cómo se relacionan entre sí?

* Los wireframes definen cómo será la UI.
* La arquitectura Android define cómo se dividirá el código.
* La base de datos respalda la información mostrada en esas pantallas.
* MVVM permite que la app sea modular y fácil de escalar.
* SQLite hace posible guardar datos de forma local con alto rendimiento.


## 6. ¿Por qué son esenciales las bases de datos?
### Porque permiten:
* Guardar datos sin depender de internet.
* Mantener integridad y consistencia.
* Registrar eventos que luego pueden ser analizados.
* Definir relaciones entre información.
* Una app sin base de datos no puede ofrecer persistencia ni personalización.


## 7. Relación entre bases de datos y ciencia forense digital
* La ciencia forense usa las bases de datos para rastrear:
* Cambios en los registros.
* Actividad sospechosa.
* Accesos no autorizados.
* Fechas y horas exactas de acciones.

Por eso es vital que el diseño de la base de datos mantenga integridad, timestamps y reglas que permitan auditar.


## 8. Introducción al almacenamiento de datos en Android (SQLite)
* Basado en la guía oficial:
* SQLite es una base de datos local, rápida y ligera.
* No requiere servidor externo.
* Ideal para apps que necesitan guardar notas, perfiles, tareas, etc.
* Funciona con consultas SQL para crear tablas, insertar, actualizar y borrar datos.


## 9. Wireframes y su importancia en este módulo
* Los wireframes permiten:
* Entender cómo se verá cada dato.
* Definir qué información debe almacenarse.
* Determinar qué tablas son necesarias.
* Conectar pantallas con funciones y base de datos.

Ejemplo:
Si un wireframe tiene una pantalla “Lista de tareas”, entonces en base de datos se necesita una tabla tareas(id, nombre, fecha, prioridad).
Viva el pn.

## 10. Instructivo final para tus compañeros

### Paso 1 – Diseñar wireframes
* Define pantallas, botones y campos visibles.
* Paso 2 – Identificar qué datos requiere cada pantalla
* Lista la información que debe ser persistente.

### Paso 3 – Crear el modelo de base de datos
* Tablas, claves primarias, relaciones.

### Paso 4 – Aplicar arquitectura MVVM
* Separar UI, lógica y datos.

### Paso 5 – Implementar SQLite
* Crear tablas, insertar, actualizar y consultar.

### Paso 6 – Documentar todo en la Wiki
* Incluye pantallas, explicación técnica y ejemplos.