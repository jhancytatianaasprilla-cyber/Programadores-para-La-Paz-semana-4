# Programadores-para-La-Paz-semana-4Panel lateral
216
modulo_02
Actividades Semana 4
Tarea Semana 4

Tarea Semana 4
Requisitos de finalización
Cierre: domingo, 31 de mayo de 2026, 00:00
Semana 4 - Guía de ejercicios y aplicación práctica
Objetivo de la semana
Comprender la estructura básica de un proyecto en Node.js, aprender a iniciar un proyecto con npm, entender qué es Express y crear un servidor básico que responda a solicitudes desde el navegador.

Entrega final
Al finalizar la actividad debes publicar la carpeta semana4 en tu repositorio de GitHub y compartir el enlace del repositorio en Moodle.

Instrucciones generales
Responde las preguntas de selección múltiple.
Realiza los ejercicios prácticos de Node.js.
Guarda las respuestas en los archivos indicados.
Publica la carpeta semana4 en tu repositorio.
Pregunta 1 — Selección múltiple
¿Qué es Node.js?

Un navegador web
Un entorno que permite ejecutar JavaScript en el servidor
Un sistema operativo
Una base de datos
Pregunta 2 — Selección múltiple
¿Qué hace el comando npm init?

Borra el proyecto
Inicializa un proyecto Node.js creando el archivo package.json
Instala internet
Crea una base de datos
Pregunta 3 — Selección múltiple
¿Qué es Express en Node.js?

Un sistema de diseño gráfico
Un framework para construir servidores y APIs en Node.js
Un sistema operativo
Un editor de código
Pregunta 4 — Selección múltiple
¿Qué hace una ruta en una aplicación web?

Guarda archivos en el computador
Define cómo responde el servidor cuando un usuario accede a una URL
Instala programas
Crea una base de datos
Pregunta 5 — Crear carpeta de la semana
Dentro de tu proyecto crea la carpeta:

semana4
Luego entra a ella desde la terminal:

cd semana4
Pregunta 6 — Inicializar proyecto Node.js
Dentro de la carpeta semana4 ejecuta:

npm init -y
Esto creará el archivo:

package.json
Luego instala Express:

npm install express
Pregunta 7 — Crear el servidor básico
Crea el archivo:

server.js
Dentro escribe el siguiente código:

const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Servidor funcionando correctamente');
});

app.listen(3000, () => {
  console.log('Servidor ejecutándose en puerto 3000');
});
Pregunta 8 — Ejecutar el servidor
Desde la terminal ejecuta:

node server.js
Luego abre el navegador y visita:

http://localhost:3000
Debes ver el mensaje:

Servidor funcionando correctamente
Pregunta 9 — Reflexión de la semana
Crea el archivo:

reflexion-semana4.txt
Escribe un texto de 8 a 10 líneas respondiendo la siguiente pregunta:

¿Por qué es importante que las comunidades o iniciativas ciudadanas puedan construir herramientas tecnológicas propias utilizando tecnologías abiertas como Node.js?
Pregunta 10 — Publicar la actividad en Git
Una vez completada la actividad ejecuta los siguientes comandos:
Respuesta
Es importante porque usar tecnologías abiertas como Node.js le da a las comunidades autonomía, transparencia y flexibilidad para resolver sus propios problemas.

git add .
git commit -m "Actividad semana 4"
git push
Archivo de respuestas
Las respuestas de selección múltiple deben guardarse en un archivo llamado:

preguntas-semana4.txt
El archivo debe tener una estructura similar a esta:

Pregunta 1: Respuesta _B_
Pregunta 2: Respuesta _B_
Pregunta 3: Respuesta _B_
Pregunta 4: Respuesta _B__
Verificación final
En tu repositorio debe aparecer la carpeta semana4 con los siguientes archivos:

preguntas-semana4.txt
package.json
server.js
reflexion-semana4.txt
Entrega en Moodle
Debes publicar en Moodle:

El enlace de tu repositorio de GitHub.
La verificación de que la carpeta semana4 está publicada con la actividad realizada.
