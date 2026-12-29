Caché Redis Observable en Python con @cache, @async_cache y CacheMetrics

Añadir un decorador rápido de caché Redis en Python es fácil—hasta que producción se vuelve lenta y no tienes ni idea de si tu hit rate es del 95% o del 5%.

En wredis (v1.1.1, MIT, Python >=3.9, 2 dependencias core), @cache y @async_cache se integran directamente con CacheMetrics para que servicios sync y asyncio expongan hits, misses, errors y hit_rate de serie.

Capacidades clave verificadas:
- Paridad sync y asyncio nativo: Usa @cache para funciones síncronas y @async_cache para corrutinas con idénticos parámetros ttl, prefix y key_builder.
- Telemetría integrada CacheMetrics: Pasa metrics = CacheMetrics() para medir hits, misses, errors y hit_rate en tiempo real sin añadir contadores externos.
- Límites claros de error: Las operaciones de caché exponen excepciones estructuradas CacheError en lugar de ocultar fallos de serialización o conexión.

Instala y prueba:
pip install wredis

from wredis.decorators import CacheMetrics, cache

metrics = CacheMetrics()

@cache(ttl=60, metrics=metrics)
def get_profile(user_id: int):
    return {"id": user_id, "role": "engineer"}

print(get_profile(42))
print(get_profile(42))
print("Hits:", metrics.hits, "Misses:", metrics.misses, "Hit rate:", metrics.hit_rate)

Límites honestos: Requiere un servidor Redis accesible (se incluye examples/environment/docker-compose.yml para pruebas locales), pytest en local usa fakeredis vía wredis[dev], y pyproject.toml exige fail_under = 95 con mypy y ruff.

¿Mides el hit rate de caché Redis por decorador en tus servicios Python o solo a nivel de servidor?

https://github.com/wisrovi/wredis

#Python #Redis #Caching #OpenSource #WisroviSuite
