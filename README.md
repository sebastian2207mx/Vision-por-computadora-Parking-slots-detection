# Parking Slots Detection

Sistema de visión por computadora para detectar espacios de estacionamiento libres y ocupados usando YOLO, OpenCV y archivos JSON de polígonos.

Este proyecto utiliza videos reales del estacionamiento de mi universidad y polígonos previamente trazados para identificar si cada espacio se encuentra libre u ocupado.

## Contenido del proyecto

La versión completa incluye:

* Código fuente del sistema
* Videos originales de las secciones A y B del estacionamiento
* Archivos JSON con los polígonos de estacionamiento trazados
* Archivo `requirements.txt` con las librerías necesarias
* Recursos adicionales utilizados por el sistema

## Importante

Los videos incluidos son necesarios porque los polígonos fueron trazados específicamente sobre esos videos.
Si se cambian los videos, los archivos JSON no coincidirán correctamente con los espacios de estacionamiento.

## Instalación

Después de descargar y descomprimir la versión completa del proyecto, abrir una terminal dentro de la carpeta principal y ejecutar:

```bash
pip install -r requirements.txt
```
(requirements.txt Le descargara e instalara todas las librerias con las versiones necesarias para correr el programa tal cual fue creado).


## Ejecución

Ejecutar el archivo principal del proyecto:

```bash
python main.py
```

## Notas
El archivo con videos y todo lo necesario para ejecutar el programa se encuentra disponible en la sección de Releases.
