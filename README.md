# slack-sheets-automation

Este proyecto automatiza la extracción de mensajes de un canal específico de **Slack** hacia **Google Sheets** mediante **Make**. Transforma la comunicación efímera en un registro estructurado y auditable de fecha, autor y contenido en tiempo real, optimizando el seguimiento de datos sin intervención manual.

## 🚀 Arquitectura del Flujo
El flujo actúa como un puente inteligente que monitorea la actividad y organiza la información automáticamente.

![Diagrama de Integración](automacion-slack-sheets.png)

## 🛠️ Detalles Técnicos
* **Disparador:** Monitoreo en tiempo real de un canal específico en el espacio de trabajo de Slack.
* **Procesamiento:** Filtrado y mapeo de metadatos mediante Make (Integromat).
* **Destino:** Registro organizado en Google Sheets con la siguiente estructura de columnas:
    * `Fecha y Hora`
    * `Canal`
    * `Usuario`
    * `Mensaje`
    * `Tema`

## 📦 Instalación y Replicación
Para implementar esta automatización en tu propio entorno, seguí estos pasos:

1. **Importar Escenario:** Descargá el archivo `blueprint-slack-to-sheets.json` de este repositorio.
2. **Cargar en Make:** En tu panel de Make, creá un nuevo escenario y seleccioná la opción **"Import Blueprint"** desde el menú de configuración.
3. **Conexiones:** * Vinculá tu cuenta de Slack y seleccioná el canal que deseás auditar.
   * Conectá tu Google Sheets y mapeá las columnas según la estructura mencionada arriba.
4. **Activar:** Guardá los cambios y activá el switch del escenario a **ON**.

## 📝 Notas de Uso
Este flujo está diseñado para mantener la integridad de los datos incluso en canales con alto volumen de mensajes, asegurando que cada interacción quede documentada para análisis posteriores o reportes de gestión.
