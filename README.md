Mente en Juego · Colección de Minijuegos Interactivos

Plataforma web interactiva que reúne una colección de minijuegos diseñados para ejercitar la agilidad mental, la lógica, la atención y el pensamiento estratégico desde el navegador.

Propósito del proyecto

Este proyecto ofrece experiencias lúdicas ligeras y accesibles en entorno web, ideales tanto para el entretenimiento rápido como para actividades educativas o de entrenamiento cognitivo.

Juegos incluidos

• Arriba y Abajo (arriba_y_abajo/): Dinámica interactiva de desplazamiento, reflejos o secuencia vertical.
• Elefante Inflable (elefante_infable/): Minijuego temático con mecánicas interactivas visuales.
• Encrucijada (encrucijada/): Desafío de lógica, toma de decisiones o navegación de rutas.

Estructura del repositorio

• index.html — Menú principal y punto de entrada a los diferentes minijuegos.
• index.js — Lógica general de navegación e interacción de la interfaz principal.
• index_old.html — Versión anterior de respaldo de la página principal.
• package.json — Configuración del proyecto, dependencias y scripts de ejecución.
• arriba_y_abajo/, elefante_infable/, encrucijada/ — Carpetas independientes con los recursos y la lógica de cada juego.

Uso local

1. Clona este repositorio en tu equipo:
git clone https://github.com/SantosXPC/mente-en-juego.git
2. Ingresa a la carpeta del proyecto:
cd mente-en-juego
3. Si el proyecto utiliza dependencias o scripts definidos en package.json, instálalos y ejecútalos:
npm install
npm start
4. También puedes levantar un servidor local estático para probarlo directamente en el navegador:
python3 -m http.server 8000
y abrir http://localhost:8000.

Créditos y atribución

• Desarrollo y diseño: Santos Martínez M. (SantosXPC).
• Desarrollo asistido por IA: Construido con el apoyo de Claude.
