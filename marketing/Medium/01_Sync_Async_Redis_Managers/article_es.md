# Deja de escribir boilerplate de `redis-py` en Python: managers Sync y Async unificados con métricas en `@cache`

## Cómo `wredis` envuelve `redis>=5.0.0` en 13 managers síncronos, 12 managers `asyncio` reales, HA con Sentinel/Cluster y Redis Streams forenses con solo 2 dependencias core

Todo microservicio en Python que habla con Redis acaba acumulando el mismo andamiaje: wrappers separados para código síncrono y `asyncio`, serialización JSON manual, decoradores `@cache` sin visibilidad de aciertos/fallos y configuración repetida de Sentinel o Cluster.

---

## 1. El Problema Técnico

Los equipos que usan `redis-py` crudo entre workers síncronos y endpoints FastAPI `asyncio` sufren tres puntos de fricción recurrentes:

1. **APIs Sync y Async divididas:** Mantener patrones consistentes entre jobs en segundo plano y handlers `asyncio` obliga a duplicar lógica de pools y reintentos.
2. **Caché a ciegas:** Los wrappers caseros rara vez miden `hits`, `misses`, `errors` y `hit_rate` de serie.
3. **HA y auditoría inconsistentes:** El failover con Sentinel, el enrutamiento Cluster y las trazas de auditoría suelen implementarse de forma distinta en cada servicio.

---

## 2. Decisiones Arquitectónicas

`wredis` (`v1.1.1`, MIT, Python `>=3.9`, empaquetado con `hatchling`) mantiene solo **2 dependencias core** (`redis>=5.0.0`, `loguru>=0.7.0`) y estructura Redis en cuatro decisiones:

- **13 Managers Síncronos (`wredis.sync`):** `BaseManager`, `RedisBitmapManager`, `RedisGeoManager`, `RedisHashManager`, `RedisHyperLogLogManager`, `RedisKeyValueManager`, `RedisPipelineManager`, `RedisPubSubManager`, `RedisQueueManager`, `RedisSetManager`, `RedisSortedSetManager`, `RedisStreamManager` y `RedisTransactionManager`.
- **12 Managers Async Nativos (`wredis.async_api`):** Paridad real con `asyncio` sin wrappers basados en hilos, más `@async_cache`.
- **`@cache` + `CacheMetrics`:** Contadores integrados de aciertos/fallos/errores (`wredis/decorators.py`) y excepciones explícitas (`CacheError`).
- **Alta Disponibilidad y Auditoría Forense:** `SentinelRedisManager` y `ClusterRedisManager` (`wredis.ha`), además de `record_forensic_entry()` escribiendo entradas estructuradas en `_forensic_audit_log` (`wredis.forensic`).

---

## 3. Implementación y Código Real

Instala el paquete:

```bash
pip install wredis
```

Ejemplo verificado de Hash + `@cache` usando `RedisHashManager.create_hash` y `read_hash`:

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

Para operaciones clave-valor simples, `RedisKeyValueManager` y `AsyncRedisKeyValueManager` exponen `.set()` y `.get()`, mientras los helpers de alto nivel (`publish()`, `subscribe()`, `enqueue()`, `xadd()`) residen en `wredis/__init__.py`.

---

## 4. Trade-offs y Límites Honestos

- **Infraestructura Redis requerida:** `wredis` envuelve `redis>=5.0.0` y necesita una instancia Redis, Sentinel o Cluster accesible (se incluye Docker Compose en `examples/environment/docker-compose.yml`).
- **Dependencia de tests locales:** Ejecutar `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`), ya que `tests/conftest.py` importa `fakeredis` directamente.

---

## 5. Verificación y Resultados Observados

- **Suites de pruebas y calidad (`pyproject.toml` y `tests/unit/`):** Chequeos configurados con `mypy`, `ruff` y `pytest` (`fail_under = 95` en `pyproject.toml`) junto a pruebas unitarias en `tests/unit/`.
- **Suites de ejemplos:** Ejemplos reproducibles `sync/`, `async/`, `basic/` y `18_ghost_table_audit` en `examples/`.

---

## 6. Conclusiones

Si tus servicios Python usan Redis tanto en workers síncronos como en APIs `asyncio`, unificarlos bajo `wredis.sync` y `wredis.async_api` elimina boilerplate mientras añade `CacheMetrics`, HA con Sentinel/Cluster y streams forenses.

¿Qué boilerplate de Redis eliminarías primero en tu stack Python?

---

## Recursos

- **Repositorio GitHub (MIT):** https://github.com/wisrovi/wredis
