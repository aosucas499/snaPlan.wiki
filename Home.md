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

### 2. Activar el Motor (Apps Script)
Al copiar la hoja, el código ya viene incluido, pero necesitas activarlo para tu cuenta:
1. En tu hoja, ve a **Extensiones > Apps Script**.
2. Verás que los archivos `Código.gs` e `Index.html` ya están allí. No toques nada.

### 3. Autorización de Permisos ⚠️
Es fundamental para que el sistema pueda crear archivos en tu Google Drive:
1.  En el editor de script, selecciona la función `crearDocumentoDia` en la barra superior.
2.  Pulsa el botón **▶️ Ejecutar**.
3.  Te saldrá un aviso de "Autorización necesaria". Pulsa en **Revisar permisos**.
4.  Elige tu cuenta de Google.
5.  **Importante:** Verás un aviso de "Google no ha verificado esta aplicación". Pulsa en **Configuración avanzada** y luego abajo donde dice **Ir a Proyecto (no seguro)**.
6.  Pulsa **Permitir**.

### 4. Publicar la Aplicación
1.  Pulsa el botón azul **Implementar > Nueva implementación**.
2.  En el engranaje de "Tipo", elige **Aplicación Web**.
3.  Configura:
    * **Ejecutar como:** Tu cuenta.
    * **Quién tiene acceso:** Solo yo.
4.  Pulsa **Implementar** y copia la **URL de la aplicación web**. ¡Esa es la dirección que debes usar en tu móvil o PC!

