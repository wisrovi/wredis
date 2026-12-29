### Tweet 1/3
Mantener wrappers separados para Redis síncrono y asyncio, codecs JSON manuales y @cache sin métricas en microservicios Python frena a los equipos.

wredis (v1.1.1, MIT) unifica 13 managers sync + 12 asyncio nativos con 2 deps core. 🧵

### Tweet 2/3
from wredis.sync import RedisHashManager, cache

m = RedisHashManager()
m.create_hash("users", "1", {"name": "Alice"})

@cache(ttl=60)
def get_user(uid: int):
    return m.read_hash("users", str(uid))

Incluye CacheMetrics, Sentinel/Cluster HA y _forensic_audit_log.

### Tweet 3/3
Requiere un servidor Redis/Sentinel/Cluster (incluye docker-compose); pytest usa fakeredis vía wredis[dev].

pip install wredis

¿Qué boilerplate de Redis borrarías primero?
https://github.com/wisrovi/wredis

#Python #Redis #WisroviSuite
