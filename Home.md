# **Welcome to the Proyecto-Web-Final-GIT-EDC wiki!**

# Proyecto Web de Inicio de Sesión Básico.

Este proyecto es una sencilla página web que permite a los usuarios iniciar sesión con un nombre de usuario y contraseña. Una vez autenticados, se muestra un mensaje de bienvenida y la opción de cerrar sesión.

## Componentes principales del proyecto.

- Formulario de inicio de sesión con campos para usuario y contraseña.
- Validación básica para asegurar que ambos campos sean completados.
- Cambio de vista tras iniciar sesión, mostrando un mensaje de bienvenida.
- Opción para cerrar sesión y volver a la pantalla de inicio de sesión.

## Cómo opera.

El proyecto está compuesto por tres archivos principales:

### 1. `index.html`

Es la estructura básica de la página web. Incluye:

- Un formulario de inicio de sesión con campos para ingresar el usuario y la contraseña.
- Un contenedor oculto que muestra un mensaje de bienvenida y un botón para cerrar sesión.

### 2. `style.css`

Define el estilo visual de la página, incluyendo la disposición, colores y estilos de los elementos para que la interfaz sea amigable y clara.

### 3. `script.js`

Contiene la lógica de interacción:

- Cuando el usuario envía el formulario, se verifica que los campos no estén vacíos.
- Si los datos son correctos, se oculta el formulario y se muestra un mensaje de bienvenida con el nombre de usuario.
- El botón de cerrar sesión restablece la vista a la pantalla de inicio de sesión.

## Pasos para interactuar con la Web.

1. Abre el archivo `index.html` en tu navegador web.
2. Ingresa un nombre de usuario y una contraseña (puedes usar cualquier valor, ya que no hay validación contra una base de datos).
3. Haz clic en "Ingresar" para acceder.
4. Para cerrar sesión, haz clic en "Cerrar Sesión".

## Resumen.

Este proyecto es una demostración básica y **`no implementa mecanismos de seguridad reales para autenticación`**. Sólo es una pequeña demostración de como implementar HTML,CSS Y JS para interactuar con una web.

---
