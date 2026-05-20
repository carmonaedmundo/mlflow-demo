# MLflow 3.0: Crea, evalúa y despliega IA

Workshop práctico para aprender las capacidades de **MLflow 3.0** en la plataforma **Databricks**. El material está pensado para sesiones presenciales o virtuales con varios participantes ejecutando notebooks en paralelo en un workspace compartido.

## Descripción

Este repositorio contiene una serie de notebooks Jupyter que recorren el ciclo de vida de aplicaciones de IA generativa con MLflow 3.0: desde la **observabilidad** (tracing) y la **evaluación** de LLMs, hasta el **registro y versionado de prompts** y el **ML clásico** con autolog y Unity Catalog.

Los ejercicios usan la **Foundation Model API** de Databricks (modelo `databricks-claude-sonnet-4`) y el cliente OpenAI apuntando al endpoint de serving del workspace. Cada participante trabaja en su propio espacio de experimentos, aislado por nombre de usuario, para evitar colisiones en entornos compartidos.

El workshop complementa la presentación *«MLflow 3.0: Crea, evalúa y despliega IA»*, que cubre los cuatro pilares de MLflow 3.0 en GenAI: **Tracing**, **Evaluation**, **Lakehouse Monitoring** y **Prompt Registry**.

## Contenido del repositorio

| Archivo / carpeta | Descripción |
|-------------------|-------------|
| `00_Setup.ipynb` | Validación del entorno y configuración del experimento |
| `01_Tracing.ipynb` | Trazas con autolog, decoradores `@mlflow.trace` y spans manuales |
| `02_Evaluacion.ipynb` | Evaluación de LLMs con judges integrados y scorers personalizados |
| `03_Prompt_Registry.ipynb` | Versionado de prompts y aliases (`staging`, `produccion`, etc.) |
| `04_ML_Clasico.ipynb` | Autolog de sklearn y registro de modelos en Unity Catalog |

## Requisitos previos

- Workspace de **Databricks** con **Runtime ML 15.4** o superior
- Acceso a **Foundation Model API** (modelo `databricks-claude-sonnet-4`)
- **Unity Catalog** habilitado (necesario para el notebook `04_ML_Clasico.ipynb`)
- Variables de entorno (solo si ejecutas fuera de Databricks):
  - `DATABRICKS_HOST`
  - `DATABRICKS_TOKEN`

## Orden de ejecución

Los notebooks deben ejecutarse **en secuencia** en un cluster con Runtime ML 15.4+:

```
00_Setup.ipynb
    ↓
01_Tracing.ipynb
    ↓
02_Evaluacion.ipynb      (usa traces generados en 01)
    ↓
03_Prompt_Registry.ipynb  (independiente de 02, depende de 00)
04_ML_Clasico.ipynb       (independiente de 02 y 03, depende de 00)
```

> **Nota:** `03_Prompt_Registry` y `04_ML_Clasico` no dependen entre sí; ambos requieren haber completado `00_Setup`.

## Cómo empezar

1. Clona o importa este repositorio en tu workspace de Databricks.
2. Crea o selecciona un cluster con **Databricks Runtime ML 15.4+**.
3. Abre `00_Setup.ipynb` y ejecuta todas las celdas.
4. Continúa con `01_Tracing.ipynb` y el resto en orden.
5. Revisa los resultados en **Experiments** del workspace: cada participante escribe en `/Users/{usuario}/workshop_mlflow3`.

Si alguna celda de setup falla (versión de MLflow, acceso al modelo, permisos de UC), corrígelo antes de avanzar.

## Arquitectura del workshop

- **Experimento:** `/Users/{usuario}/workshop_mlflow3`
- **Aislamiento:** el identificador `usuario_limpio` (usuario sin dominio ni caracteres especiales) se usa en nombres de recursos para evitar conflictos entre asistentes.
- **LLM:** cliente OpenAI configurado contra `{workspace_url}/serving-endpoints` (Foundation Models API).

## APIs principales que verás

| Área | APIs / patrones |
|------|-----------------|
| Tracing | `mlflow.openai.autolog()`, `@mlflow.trace`, `mlflow.start_span()`, `mlflow.search_traces()` |
| Evaluación | `mlflow.genai.evaluate()`, judges (`Correctness`, `RelevanceToQuery`, `Guidelines`, `Safety`), `@scorer` |
| Prompts | `mlflow.genai.register_prompt()`, `load_prompt()`, `set_prompt_alias()` |
| ML clásico | `mlflow.sklearn.autolog()`, registro en Unity Catalog (`main.default`) |


## Recursos adicionales

- [MLflow 3.0: unified AI experimentation, observability and governance](https://www.databricks.com/es/blog/mlflow-30-unified-ai-experimentation-observability-and-governance) (blog Databricks)
- Documentación oficial de [MLflow](https://mlflow.org/docs/latest/)

## Licencia y uso

Material de enablement interno / taller. Adapta nombres de experimentos y recursos si reutilizas el contenido en otro workspace o cuenta.
