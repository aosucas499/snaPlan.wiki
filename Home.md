# 🍎 SnaPlan - Programador Docente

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

### 2. Configurar tu Horario (Muy importante) 📅

<p align="center">
  <img src="https://github.com/aosucas499/snaPlan/blob/main/pictures/Captura%20de%20pantalla%20de%202026-04-13%2023-51-40.png?raw=true" width="450" alt="Configuración de Horario">
</p>

Para que las clases aparezcan en tu móvil, debes rellenar la pestaña **`horario`** de la siguiente forma:
* **Columna A (Horas):** Escribe los tramos horarios (ej: `08:00`, `09:00`). Es vital que uses el formato `HH:mm`.
* **Columnas B a F:** Corresponden a Lunes, Martes, Miércoles, Jueves y Viernes.
* Escribe el **Nombre del Grupo o Asignatura** en la celda donde coincidan la hora y el día.

### 3. Publicar tu Aplicación 📱
1.  En el menú superior de tu hoja, ve a **Extensiones > Apps Script**.
2.  Pulsa el botón azul **Implementar > Nueva implementación**.
3.  Selecciona el tipo **Aplicación Web**.
4.  Configura estos dos puntos:
    * **Ejecutar como:** Tu cuenta.
    * **Quién tiene acceso:** Solo yo (esto garantiza que tus datos sean privados).
5.  Pulsa **Implementar**.

### 4. Autorización Final (Solo la primera vez) ⚠️
Al abrir el enlace que te ha dado Google, verás una pantalla de aviso:
1.  Pulsa en **Revisar permisos** y elige tu cuenta.
2.  Si ves el aviso "Google no ha verificado esta aplicación", pulsa en **Configuración avanzada** (abajo a la izquierda).
3.  Haz clic en **Ir a SnaPlan / Proyecto (no seguro)** y pulsa **Permitir**.
4.  **¡Listo!** Tu programador ya está operativo.

---

## ✨ Funcionalidades Clave
* 📱 **Interfaz Adaptada**: Diseñada para usarse cómodamente desde el móvil en el aula.
* 📝 **Diario de Clase**: Guarda actividades y recursos para cada sesión.
* 📄 **Generador de Docs**: Crea un documento de Google Docs con la programación del día automáticamente para compartir con jefatura.
* 🟢 **WhatsApp**: Envía el resumen de la sesión a quien necesites con un botón.

---
*Desarrollado para simplificar la burocracia docente.* 🚀
