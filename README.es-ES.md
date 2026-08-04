

# Taller de MCP

## Introducción

Este repositorio de código contiene materiales para el taller del Protocolo de Contexto de Modelos (Model Context Protocol) de Anthropic

## Estructura de Directorios

```text
./
├── docker-compose.yaml            # Archivo de Docker compose
├── Dockerfile                     # Dockerfile
├── poetry.lock                    # Archivo de bloqueo de Poetry
├── pyproject.toml                 # Archivo de configuración del proyecto de Poetry
├── README.md                      # Este archivo
└── src
    ├── clients                    # Código de clientes MCP
    │   ├── pydantic_ai            # Aplicación cliente MCP con Pydantic AI y modelo AWS Bedrock (Requiere credenciales de AWS)
    │   │   ├── __init__.py
    │   │   ├── main.py            # código de la aplicación
    │   │   └── prompts.py         # Prompts para LLM
    │   ├── settings               # Configuraciones de la aplicación
    │   │   ├── __init__.py
    │   │   └── main.py
    │   └── slack                  # Cliente MCP con aplicación Slack Bolt (requiere token de API de Slack)
    │       ├── __init__.py
    │       ├── main.py            # código de la aplicación
    │       ├── manifest.yaml      # archivo de manifiesto de la aplicación de Slack
    │       └── prompts.py         # Prompts para LLM
    └── servers                    # Código de servidores MCP
        ├── download               # Servidor MCP para descargar páginas HTML
        │   ├── __init__.py
        │   ├── main.py
        │   └── utils.py
        ├── online_search          # Servidor MCP para Google Programmable Search (requiere clave API)
        │   ├── __init__.py
        │   └── main.py            # código de la aplicación
        ├── settings               # Configuraciones de la aplicación
        │   ├── __init__.py
        │   └── main.py
        └── today                  # Servidor MCP que devuelve la fecha actual en varios formatos. Se utiliza para ayudar a los LLM a calcular fechas en relación con la fecha actual
            ├── __init__.py
            └── main.py             # código de la aplicación
```

## Servidores MCP

### Descarga

Este servidor descarga el contenido HTML de una URL dada. Utiliza la biblioteca `httpx` para descargar el contenido.

Luego convierte el contenido HTML a texto Markdown. Esto facilita que los LLM lean y comprendan el contenido.

### Búsqueda en Línea

Este servidor utiliza la API de Google Programmable Search para buscar en la web una consulta dada. Requiere que se configure una clave API en las variables de entorno `GOOGLE_API_KEY` y `GOOGLE_SEARCH_ENGINE_ID`

Consulte [Google Programmable Search API](https://developers.google.com/custom-search/v1/overview) para obtener más información.

### Hoy

Este servidor devuelve la fecha de hoy en varios formatos. Se utiliza para ayudar a los LLM a calcular fechas en relación con la fecha actual.

Por ejemplo, ayudará a los LLM a responder preguntas como `¿Qué ocurrió el martes pasado?`

## Clientes MCP

### Pydantic AI

Este cliente MCP utiliza el modelo de Pydantic AI desde AWS Bedrock. Requiere que las credenciales de AWS estén configuradas en las variables de entorno.

Este no es un cliente interactivo; carga el modelo y ejecuta una tarea para presentar los resultados en STDOUT.

De forma predeterminada, utiliza el modelo Claude 3.7 de AWS Bedrock.

### Slack

Este cliente MCP extiende el cliente de Pydantic AI para funcionar con Slack. Utiliza la biblioteca Slack Bolt para crear una aplicación de Slack.

Requiere que se configure un token de API de Slack en las variables de entorno `SLACK_BOT_TOKEN` y `SLACK_APP_TOKEN`. Puede crear una aplicación de Slack y obtener los tokens desde la API de Slack utilizando el archivo de manifiesto `src/clients/slack/manifest.yaml`

## Ejecución del código

Por definir
