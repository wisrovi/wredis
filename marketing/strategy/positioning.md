# Positioning — WRedis

- **Problema principal:** Usar `redis-py` crudo obliga a repetir serialización, pools, reintentos, métricas de caché y configuración de Sentinel/Cluster en cada servicio Python.
- **Solución:** `wredis` ofrece 13 managers síncronos y 12 asíncronos sobre `redis>=5.0.0` con `@cache`/`@async_cache` + `CacheMetrics`, `SentinelRedisManager`/`ClusterRedisManager` y auditoría forense en `_forensic_audit_log`.
- **Propuesta de valor:** API unificada Sync/Async con solo 2 dependencias core (`redis`, `loguru`), tipado estático y paridad entre estructuras Redis.
- **Objeciones y límites honestos:** Requiere un servidor Redis accesible (Docker Compose en `examples/environment/`) y la suite de tests local requiere `fakeredis` (`[dev]`).
