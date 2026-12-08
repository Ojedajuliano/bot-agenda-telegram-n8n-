# Bot de Agenda por Voz con Telegram, n8n y Gemini

Automatización self-hosted que recibe notas de voz en Telegram, extrae fechas, horarios y títulos mediante procesamiento de audio multimodal con **Google Gemini** y agenda eventos automáticamente en **Google Calendar**, devolviendo confirmación al usuario.

## Arquitectura y Flujo de Datos

1. **Telegram Trigger:** Escucha mensajes entrantes mediante webhook expuesto a través de Cloudflare Tunnel.
2. **Filtro Condicional (`If`):** Valida la existencia del objeto `message.voice` para procesar únicamente notas de voz y descartar mensajes de texto o archivos no soportados.
3. **Descarga Binaria (`Telegram - Get a file`):** Recupera el archivo de audio (`.oga`) mediante su `file_id` y lo adjunta al flujo como propiedad binaria.
4. **Análisis Multimodal (`Google Gemini`):** Envía el audio binario junto con la marca temporal actual (`$now`) en zona horaria `UTC-3` al modelo `gemini-3.5-flash-lite` para interpretar lenguaje natural relativo (ej. *"mañana a las 4 de la tarde"*) y estructurar la salida en formato JSON.
5. **Normalización (`Code - JavaScript`):** Limpia la respuesta de texto del modelo y parsea las propiedades `titulo`, `inicio`, `fin` y `descripcion`.
6. **Agendamiento (`Google Calendar`):** Crea el evento en el calendario principal utilizando formato ISO 8601 con offset `-03:00`.
7. **Confirmación (`Telegram`):** Responde al `chat.id` original con el resumen del evento agendado.

## Stack Tecnológico

* **Orquestación:** n8n (Self-hosted)
* **Contenedores:** Docker & Docker Compose
* **Exposición HTTPS:** Cloudflare Tunnel (`cloudflared`)
* **IA Multimodal:** Google Gemini API (`gemini-3.5-flash-lite`)
* **Integraciones:** Telegram Bot API, Google Calendar API (OAuth 2.0)

## Instalación y Despliegue Local

### Requisitos previos

* Docker y Docker Compose instalados.
* Token de bot de Telegram (`@BotFather`).
* API Key de Google AI Studio.
* Credenciales OAuth 2.0 (Client ID y Client Secret) con Google Calendar API habilitada en Google Cloud Console.

### Pasos

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Ojedajuliano/bot-agenda-telegram-n8n-.git
   cd bot-agenda-telegram-n8n-
   ```

2. Levantar los contenedores inicialmente para obtener la URL pública de Cloudflare Tunnel:

   ```bash
   docker compose up -d
   docker compose logs -f tunnel
   ```

3. Copiar la URL `https://....trycloudflare.com` que aparece en los logs del túnel, actualizar la variable `WEBHOOK_URL` en `docker-compose.yml` y reiniciar `n8n`:

   ```bash
   docker compose up -d
   ```

4. Acceder a la interfaz web de n8n en `http://localhost:5678`, importar el archivo `workflow.json` y configurar las credenciales de:
   * **Telegram Bot API** (en los nodos `Telegram Trigger`, `Get a file` y `Send a text message`).
   * **Google Gemini (PaLM) API** (en el nodo `Analyze audio`).
   * **Google Calendar OAuth2 API** (en el nodo `Create an event` y seleccionar el calendario deseado).

5. Activar el workflow en n8n y enviar una nota de voz al bot en Telegram para probarlo.
