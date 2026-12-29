---
title: "Deja de escribir boilerplate de redis-py en Python: managers Sync y Async unificados con métricas en @cache"
published: false
tags:
  - python
  - redis
  - opensource
  - spanish
---

Mantener wrappers separados para código síncrono y `asyncio` en Redis, códecs JSON manuales, helpers `@cache` sin visibilidad y configuración repetida de Sentinel/Cluster en cada microservicio Python frena a cualquier equipo.

## La Solución (`wredis` v1.1.1, MIT)

`wredis` (Python `>=3.9`, 2 dependencias core: `redis>=5.0.0` y `loguru>=0.7.0`) unifica 13 managers síncronos (`wredis.sync`), 12 managers `asyncio` nativos (`wredis.async_api`), `@cache` / `@async_cache` con `CacheMetrics`, HA con Sentinel/Cluster (`wredis.ha`) y auditoría forense (`_forensic_audit_log`).

### Instalación

```bash
pip install wredis
```

### Ejemplo Ejecutable

```python
from wredis.sync import RedisHashManager, cache

manager = RedisHashManager()
manager.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(user_id: int):
    return manager.read_hash("users", str(user_id))
```

## 4 Diferenciadores Arquitectónicos

1. **Paridad `asyncio` real en 12 estructuras:** `wredis.async_api` usa `asyncio` nativo (sin wrappers con hilos) reflejando `wredis.sync`, con `.set()` / `.get()` en `RedisKeyValueManager` / `AsyncRedisKeyValueManager` y helpers de alto nivel (`publish`, `subscribe`, `enqueue`, `xadd`).
2. **Caché observable (`@cache` + `CacheMetrics`):** Registra `hits`, `misses`, `errors` y `hit_rate` junto a excepciones explícitas (`CacheError`).
3. **Alta disponibilidad y auditoría forense:** Incluye `SentinelRedisManager`, `ClusterRedisManager` y `record_forensic_entry()` escribiendo eventos estructurados en `_forensic_audit_log`.
4. **Infraestructura y límites de test honestos:** Requiere un servidor Redis / Sentinel / Cluster accesible (`examples/environment/docker-compose.yml` incluido), y correr `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`). `pyproject.toml` exige `fail_under = 95` con `mypy` y `ruff`.

¿Qué parte del boilerplate de Redis eliminarías primero en tus servicios Python?

**Repositorio (MIT):** https://github.com/wisrovi/wredis
