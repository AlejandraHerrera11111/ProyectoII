# Huellas en Casa

## Problema y usuarios
La protectora necesita publicar los animales que tiene disponibles y organizar las solicitudes de adopción.
La aplicación reúne la información de cada animal y las solicitudes en un mismo lugar.
Está dirigida a personas interesadas en adoptar y al equipo de la protectora.

## Funcionalidad 1
Consultar y filtrar el catálogo de animales disponibles, con una ficha que muestra su foto, edad, tamaño y descripción.

## Funcionalidad 2
Enviar solicitudes de adopción desde la ficha de un animal para que la protectora pueda consultarlas.

## Stack
HTML, CSS y JavaScript para la interfaz web; Python con FastAPI para crear la API; PostgreSQL para guardar los animales y las solicitudes. FastAPI se conectará a PostgreSQL mediante SQLAlchemy y el controlador psycopg.

## Agente elegido
Agente principal: Claude. Si Claude no está disponible o se agota la cuota, usaremos GitHub Copilot.

## Equipo
Equipo: Mauro, Francisco, Ricardo y Alejandra.
Revisor: Ricardo.

## Riesgos
El inicio de sesión y los avisos por correo pueden ampliar demasiado el proyecto. Si falta tiempo, se dejarán fuera y la protectora consultará las solicitudes desde una pantalla sencilla.