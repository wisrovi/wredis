# Caché Redis Observable en Python con @cache, @async_cache y CacheMetrics

## Cómo la telemetría de hits/misses por decorador y el manejo explícito de CacheError eliminan el caching a ciegas en servicios Python sync y asyncio

Añadir un decorador `@cache` en Python es trivial—hasta que producción se vuelve lenta y no sabes si un endpoint crítico tiene un hit rate del 95% o del 5%.

Las estadísticas globales `INFO stats` de Redis muestran aciertos totales de todo el clúster, pero no te dicen qué función Python está fallando la serialización, perdiendo claves o sufriendo misses por un prefijo mal configurado.

Este artículo explica cómo **wredis** (`v1.1.1`, licencia MIT, Python `>=3.9`, 2 dependencias core: `redis>=5.0.0`, `loguru>=0.7.0`) resuelve el caching ciego en servicios síncronos y `asyncio` nativos.

---

## 1. Decisiones arquitectónicas en `wredis.decorators`

1. **Decoradores unificados sync y `asyncio` nativo (`wredis/decorators.py#L98-L170`):** `@cache` (para funciones síncronas con `redis.StrictRedis`) y `@async_cache` (para corrutinas con `redis.asyncio.Redis`) comparten exactamente la misma interfaz: `ttl`, `prefix`, `key_builder`, `redis_client` y `metrics`.
2. **`CacheMetrics` por función (`wredis/decorators.py#L18-L45`):** Pasar una instancia `CacheMetrics()` registra `hits`, `misses`, `errors` y `hit_rate` calculado en tiempo real.
3. **Límites explícitos con `CacheError`:** En lugar de ocultar fallos de serialización o conexión, los errores de caché lanzan excepciones estructuradas `CacheError` mientras incrementan `metrics.errors`.

---

## 2. Implementación y ejemplo ejecutable

```bash
pip install wredis
```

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

---

## 3. Límites honestos de infraestructura y pruebas

- **Requiere Redis activo:** Ejecutar `@cache` y `@async_cache` contra claves reales requiere un servidor Redis accesible (`examples/environment/docker-compose.yml` incluido para desarrollo local).
- **Telemetría en proceso:** `CacheMetrics` agrega `hits`, `misses`, `errors` y `hit_rate` por instancia dentro del proceso worker Python.
- **Dependencias de test y puerta de calidad:** Ejecutar `pytest` localmente requiere `fakeredis` (`pip install "wredis[dev]"`), mientras `pyproject.toml` exige cobertura `fail_under = 95` junto con `mypy` y `ruff`.

---

## 4. Conclusiones

Combinar `@cache` y `@async_cache` con `CacheMetrics` por función ofrece visibilidad inmediata de la eficiencia de caché sin duplicar wrappers personalizados entre servicios sync y `asyncio`.

¿Mides el hit rate de caché Redis por decorador en tus servicios Python o solo a nivel de servidor?

**Recursos:**
- Código fuente (13 managers sync + 12 asyncio nativos, MIT): https://github.com/wisrovi/wredis
