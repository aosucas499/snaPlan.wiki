# 📔 📅 SnaPlan - Programador Docente

Aplicación web de programación diaria **Google Apps Script**. Visualiza tu horario, programa actividades y genera documentos oficiales automáticamente.

<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Screenshot_2026-04-13-23-21-07-068_com.brave.browser-edit.jpg?raw=true" width="280" alt="SnaPlan Preview">
</p>

## 🚀 Instalación y Configuración

# NO HAGAS ESTO EN EL MóVIL, USA EL PC. 

### 1. Copiar la Plantilla de Google Sheets
Para que el sistema funcione, necesitas la estructura de tablas correcta. He preparado una plantilla para que no tengas que configurar nada manualmente:

1.  Pulsa en este enlace: **[COPIAR PLANTILLA DE SNAPLAN](https://docs.google.com/spreadsheets/d/1b1XXCwg4eW1kyosGwx1gwUXsrtZSZQXCxRIBqGtMqRE/copy)**
2.  Haz clic en el botón **"Hacer una copia"**.
3.  Ya tienes tu hoja lista con las pestañas `horario` y `Diario` configuradas.
<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura de pantalla de 2026-04-14 00-35-05.png?raw=true" width="450" alt="Copia">
</p>


### 2. Configurar tu Horario (Muy importante) 📅

Para que las clases aparezcan en tu móvil, debes rellenar la pestaña **`horario`** de la siguiente forma:
* **Columna A (Horas):** Escribe los tramos horarios (ej: `08:00`, `09:00`). Es vital que uses el formato `HH:mm`.
* **Columnas B a F:** Corresponden a Lunes, Martes, Miércoles, Jueves y Viernes.
* Escribe el **Nombre del Grupo o Asignatura** en la celda donde coincidan la hora y el día.

<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura de pantalla de 2026-04-13 23-51-40.png?raw=true" width="600" alt="horario">
</p>

### 3. Crea tu Aplicación 📱
1.  En el menú superior de tu hoja, ve a **Extensiones > Apps Script**.
2.  Pulsa el botón **Implementar > Nueva implementación**.
3.  Configura estos dos puntos:
    * **Ejecutar como:** "YO" (Tu cuenta de correo).
    * **Quién tiene acceso:** Solo yo (esto garantiza que tus datos sean privados).
4.  Pulsa **Implementar**.

<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura de pantalla de 2026-04-14 00-43-23.png?raw=true" width="600" alt="horario">
</p>

### 4. Autorización Final (Solo la primera vez) ⚠️
Al abrir el enlace que te ha dado Google, verás una pantalla de aviso:
1. Un mensaje dirá: "La aplicación web requiere que autorices el acceso a tus datos.", pulsa en "Autorizar acceso".

2. Selecciona todos los permisos, para que la webapp  pueda escribir en una hoja de cálculo en tu Drive y cree documentos de texto para compartir desde tu Drive.

<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura de pantalla de 2026-04-14 00-42-52.png?raw=true" width="600" alt="horario">
</p>

### 5. ¡Ya está lista!
Saldrá un mensaje "La implementación se ha realizado correctamente". Busca el enlace y ábrelo, esta es la webapp, guárdate el enlace en tus favoritos del navegador o [usa este tutorial para añadir enlaces web como acceso directo en el móvil Android](https://github.com/aosucas499/snaPlan/wiki/Acceso-directo-de-URL-%E2%80%90-Android) y úsalo cada día. [


<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura de pantalla de 2026-04-14 00-47-41.png?raw=true" width="600" alt="horario">
</p>
---

## ✨ Funcionalidades Clave
* 📱 **Interfaz Adaptada**: Diseñada para usarse cómodamente desde el móvil en el aula.
* 📝 **Diario de Clase**: Guarda actividades y recursos para cada sesión.
* 📄 **Generador de Docs**: Crea un documento de Google Docs con la programación del día automáticamente para compartir con jefatura.
* 🟢 **WhatsApp**: Envía el resumen de la sesión a quien necesites con un botón.

Recuerda que para verla en el navegador tendrás que estar conectado con tu cuenta de google con la que le diste el permiso.

---
*Desarrollado para simplificar la burocracia docente.* 🚀
