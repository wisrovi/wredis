---
title: "Deja de volar a ciegas con decoradores @cache en Redis: CacheMetrics por función con wredis"
published: false
tags:
  - python
  - redis
  - caching
  - opensource
---

Añadir un decorador `@cache` en Python es sencillo—hasta que producción se ralentiza y `INFO stats` a nivel de clúster en Redis no puede decirte qué función de Python tiene un 95% de aciertos y cuál un 5%.

## La solución (`wredis` v1.1.1, MIT)

Con 2 dependencias core (`redis>=5.0.0`, `loguru>=0.7.0`) y Python `>=3.9`, `wredis.decorators` combina `@cache` síncrono y `@async_cache` nativo con instancias `CacheMetrics` por función (`wredis/decorators.py#L18-L45, L98-L170`):

1. **Paridad sync y `asyncio` nativa:** `@cache` y `@async_cache` comparten los mismos parámetros `ttl`, `prefix`, `key_builder`, `redis_client` y `metrics`.
2. **Métricas `CacheMetrics` en tiempo real:** Registra `hits`, `misses`, `errors` y `hit_rate` por cada instancia `CacheMetrics`.
3. **Manejo explícito con `CacheError`:** Expone fallos de serialización y conexión en lugar de ocultarlos silenciosamente.

### Instalación

```bash
pip install wredis
```

### Ejemplo ejecutable

```python
from wredis.decorators import CacheMetrics, cache

metrics = CacheMetrics()

@cache(ttl=60, metrics=metrics)
def get_profile(user_id: int):
    return {"id": user_id, "role": "engineer"}

print(get_profile(42))
print(get_profile(42))
print("Hits:", metrics.hits, "Misses:", metrics.misses, "Hit rate:", metrics.hit_rate)
```

### Límites honestos

- Requiere un servidor Redis accesible (`examples/environment/docker-compose.yml` incluido para desarrollo local).
- `CacheMetrics` registra telemetría en proceso por cada instancia `CacheMetrics`.
- Ejecutar `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`), y `pyproject.toml` exige `fail_under = 95` junto con `mypy` y `ruff`.

¿Mides el hit rate de caché en Redis por decorador en tus servicios Python?

**Repositorio (MIT, 13 managers sync + 12 async):** https://github.com/wisrovi/wredis
