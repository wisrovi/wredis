**Versión en español (primer comentario del autor):**

Hola comunidad. Dejo también el resumen en español por si resulta útil al equipo.

Añadir un decorador `@cache` en Python es fácil—hasta que sube la latencia y `INFO stats` a nivel de clúster en Redis no te dice qué función tiene un 95% de aciertos y cuál un 5%.

Construí `wredis` (`v1.1.1`, MIT, Python `>=3.9`, 2 dependencias core: `redis>=5.0.0`, `loguru>=0.7.0`) para unificar telemetría por función y manejo explícito de errores en servicios síncronos y `asyncio` (`wredis/decorators.py#L18-L45, L98-L170`):

1. **Paridad sync y `asyncio` nativa:** `@cache` y `@async_cache` comparten los mismos parámetros `ttl`, `prefix`, `key_builder`, `redis_client` y `metrics`.
2. **`CacheMetrics` en tiempo real:** Registra `hits`, `misses`, `errors` y `hit_rate` por cada instancia `CacheMetrics`.
3. **`CacheError` explícito:** Expone fallos de serialización y conexión en lugar de ocultarlos.

Instalación: `pip install wredis`

Límites honestos: requiere un servidor Redis accesible (`examples/environment/docker-compose.yml` incluido), `CacheMetrics` registra telemetría en proceso por instancia, y los tests locales con `pytest` requieren `fakeredis` (`pip install "wredis[dev]"`), con `fail_under = 95`, `mypy` y `ruff` en `pyproject.toml`.

¿Medís el hit rate de caché en Redis por decorador en vuestros servicios Python?

Repo (MIT, 13 managers sync + 12 async): https://github.com/wisrovi/wredis
