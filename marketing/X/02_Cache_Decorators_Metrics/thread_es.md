### Tweet 1/3
INFO stats en Redis mide el hit rate global del clúster, no qué función de Python tiene un 95% de aciertos y cuál un 5% cuando sube la latencia.

### Tweet 2/3
wredis (v1.1.1, MIT, Python >=3.9, 2 deps core) combina @cache y @async_cache con CacheMetrics por función (hits, misses, errors, hit_rate) y CacheError explícito en wredis/decorators.py.

### Tweet 3/3
Requiere servidor Redis accesible (Docker Compose en examples/environment/); CacheMetrics es en proceso y pytest requiere fakeredis (wredis[dev]). ¿Medís el hit rate por función?

pip install wredis
https://github.com/wisrovi/wredis

#Python #Redis #OpenSource
