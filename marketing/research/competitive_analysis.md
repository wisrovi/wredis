# Competitive Analysis — WRedis

| Alternativa | Enfoque | Fortalezas | Debilidades frente a WRedis | Diferenciación de WRedis |
|---|---|---|---|---|
| `redis-py` crudo | Cliente oficial bajo nivel | Máximo control de comandos Redis | Sin managers por estructura, sin `@cache` con métricas, sin auditoría forense | Envuelve `redis>=5.0.0` con 13 sync + 12 async managers, `CacheMetrics` y `wredis.forensic` |
| `aioredis` (legacy) | Cliente async separado | Históricamente popular en asyncio | Deprecado/fusionado en `redis.asyncio` | `wredis.async_api` unifica 12 managers sobre `redis>=5.0.0` |
| `cachetools` | Caché en memoria Python | Cero dependencias externas | Solo local por proceso, sin persistencia ni HA | Caché distribuido en Redis con `@cache`, `@async_cache` y `CacheMetrics` |
| `walrus` | Utilidades Redis | Buen soporte de estructuras | Menor foco en paridad sync/async moderna Python `>=3.10` | Paridad completa `wredis.sync` + `wredis.async_api` + Sentinel/Cluster |
| `fastapi-cache2` | Caché para FastAPI | Integración directa HTTP | Atado al framework web | Funciona en FastAPI, workers, CLIs y pipelines (`wkafka` Claim-Check) |
