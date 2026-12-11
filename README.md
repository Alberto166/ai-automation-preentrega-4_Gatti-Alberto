# Checkpoint 3: Capa de Orquestación y Persistencia con Prefect 3.0

Repositorio de la evolución del motor de ingesta asíncrona hacia un pipeline orquestado, resiliente y observable con **Prefect 3.0** (Diplomatura AI Automatización para Data Scientist).

## Objetivo y Arquitectura

Transforma el script en un flujo trazable (`@flow`) de tareas atómicas (`@task`):
1. **`fetch_data`:** Consulta asíncrona a CoinGecko (`/api/v3/coins/markets`) con reintentos exponenciales (`retries=3`, `retry_delay_seconds=exponential_backoff(2)`) y manejo de errores HTTP (`429`, `5xx`, timeouts).
2. **`transform_data`:** Filtra nulos y normaliza registros vía `MarketDataProcessor.parse_records()`.
3. **`save_results`:** Persiste los datos en `.csv` con marca de tiempo (`crypto_market_YYYYMMDD_HHMMSS.csv`) en `data/`.

## Estructura del Proyecto

```text
ai-automation-orquestacion/
├── .devcontainer/              # Entorno Docker en VS Code
├── data/                       # CSVs persistidos con timestamp
├── src/
│   ├── ingestion/              # Cliente asíncrono y procesador de datos
│   ├── utils/                  # Configuración de logging
│   └── main.py                 # Definición del @flow y @tasks (Prefect 3.0)
├── tests/                      # Pruebas unitarias
├── .env.example / .Dockerfile  # Configuración y contenedor
└── requirements.txt            # Dependencias (prefect>=3.0.0)
```

## Instalación y Configuración

1. **Clonar y activar entorno:**
   ```bash
   git clone https://github.com
   cd checkpoint-orquestacion-prefect_GattiAlberto
   python -m venv venv && source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
2. **Instalar dependencias y configurar variables:**
   ```bash
   pip install -r requirements.txt
   cp .env.example .env
   ```

## Ejecución y Monitoreo

1. **Iniciar servidor local de Prefect:**
   ```bash
   prefect server start
   ```
   (Dashboard disponible en `http://127.0.0.1:4200`).
2. **Ejecutar el flujo:**
   ```bash
   prefect config set PREFECT_API_URL=http://127.0.0
   python -m src.main
   ```
3. **Validar:** Revisar el estado `Completed` en **Flow Runs** en el dashboard y el archivo generado en `data/`.
