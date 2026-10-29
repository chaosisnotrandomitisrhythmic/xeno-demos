# Guía de Despliegue para la Visualización Xeno Trucha

Esta guía está diseñada para desarrolladores web que buscan desplegar e integrar la visualización Xeno Trucha en un sitio web. La visualización está diseñada para ejecutarse en un entorno web y requiere una configuración de servidor HTTP debido a sus mecanismos de carga de contenido dinámico e interacción.

## Pasos para el Despliegue

### 1. Requerimiento de Servidor HTTP

La visualización no puede servirse como contenido puramente estático directamente desde el sistema de archivos debido a las restricciones de seguridad del navegador y sus mecanismos de carga de datos dinámicos. Requiere un servidor HTTP para funcionar correctamente.

### 2. Configuración de un Servidor HTTP

Cualquier servidor HTTP estándar será suficiente. Para fines de desarrollo, el servidor HTTP incorporado en Python es una opción rápida y fácil. Asegúrate de que Python 3 esté instalado en tu sistema.

**Servidor HTTP de Python:**

-   Navega al directorio raíz del proyecto donde se encuentra el archivo `index.html`.
-   Ejecuta el siguiente comando para iniciar el servidor:

```sh
python3 -m http.server 8080
```
