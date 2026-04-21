# Slack to Google Sheets Automation

Este proyecto automatiza la extracción de mensajes de canales específicos de Slack y su registro organizado en una hoja de cálculo de Google Sheets utilizando **Make (anteriormente Integromat)**.

## 1. Arquitectura del Flujo
El flujo de datos sigue la siguiente lógica:
**Slack** (Canales seleccionados) → **Make** (Filtros y Procesamiento) → **Google Sheets** (Base de datos)

## 2. Componentes del Proyecto
* **Trigger (Slack):** Escucha nuevos mensajes en canales públicos/privados seleccionados.
* **Procesamiento (Make):**
    * Filtra mensajes según el ID del canal.
    * Extrae metadatos: Texto del mensaje, Nombre del Autor, Fecha y Canal.
* **Destino (Google Sheets):** Inserta una nueva fila con el registro diario de cada interacción.

## 3. Requisitos Previos
* Cuenta en [Make.com](https://www.make.com/).
* Token de API de Slack (o conexión mediante el módulo nativo de Make).
* Documento de Google Sheets con las columnas: `Fecha`, `Canal`, `Mensaje`, `Autor`.

## 4. Configuración
1. Importar el blueprint de Make (opcional si se comparte el JSON).
2. Configurar el Webhook de Slack.
3. Mapear los campos hacia la hoja de cálculo de destino.
