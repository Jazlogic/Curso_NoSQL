# 🔰 junior_3 - Redis y Caché

## 📋 Descripción del Módulo

Este módulo te introduce a Redis, la base de datos en memoria más popular del mundo. Aprenderás sobre estructuras de datos, pub/sub, persistencia, y cómo implementar sistemas de caché eficientes para mejorar el rendimiento de tus aplicaciones.

## 🎯 Objetivos de Aprendizaje

- Comprender qué es Redis y sus características principales
- Instalar y configurar Redis en tu sistema
- Aprender las estructuras de datos de Redis
- Implementar sistemas de caché
- Trabajar con pub/sub (publicación/suscripción)
- Crear un sistema de caché para API

## 📚 Contenido Teórico

### 1. ¿Qué es Redis?

Redis (Remote Dictionary Server) es una base de datos en memoria de código abierto que funciona como almacén de estructuras de datos. Es conocida por su velocidad, flexibilidad y amplia gama de estructuras de datos.

#### Características Principales:
- **En memoria**: Todos los datos se almacenan en RAM para máximo rendimiento
- **Estructuras de datos**: Soporta strings, hashes, lists, sets, sorted sets
- **Persistencia**: Opciones para persistir datos en disco
- **Replicación**: Soporte para master-slave y cluster
- **Pub/Sub**: Sistema de mensajería en tiempo real
- **Transacciones**: Soporte para operaciones atómicas

### 2. Instalación y Configuración

#### 2.1 Instalación en Windows
1. Usar WSL2 (Windows Subsystem for Linux) o Docker
2. Con Docker: `docker run -d -p 6379:6379 redis:latest`
3. Con WSL2: seguir instrucciones de Linux

#### 2.2 Instalación en macOS
```bash
# Usando Homebrew
brew install redis

# Iniciar servicio
brew services start redis

# Verificar instalación
redis-cli ping
```

#### 2.3 Instalación en Linux (Ubuntu)
```bash
# Actualizar repositorios
sudo apt update

# Instalar Redis
sudo apt install redis-server

# Iniciar servicio
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verificar instalación
redis-cli ping
```

#### 2.4 Configuración Básica
```bash
# Editar configuración
sudo nano /etc/redis/redis.conf

# Configuraciones importantes
bind 127.0.0.1
port 6379
maxmemory 256mb
maxmemory-policy allkeys-lru
save 900 1
save 300 10
save 60 10000
```

### 3. Estructuras de Datos de Redis

#### 3.1 Strings
Los strings son el tipo de dato más básico en Redis. Pueden contener texto, números o datos binarios.

```bash
# Comandos básicos
SET key value
GET key
DEL key
EXISTS key
EXPIRE key seconds
TTL key

# Ejemplos
SET user:1 "Juan Pérez"
SET user:1:age 25
SET user:1:email "juan@email.com"
GET user:1
EXPIRE user:1 3600  # Expira en 1 hora
TTL user:1          # Ver tiempo restante
```

#### 3.2 Hashes
Los hashes son mapas de campos y valores, ideales para representar objetos.

```bash
# Comandos básicos
HSET key field value
HGET key field
HGETALL key
HDEL key field
HEXISTS key field
HKEYS key
HVALS key

# Ejemplo: Perfil de usuario
HSET user:1 name "Juan Pérez"
HSET user:1 age 25
HSET user:1 email "juan@email.com"
HSET user:1 city "Madrid"
HGETALL user:1
HGET user:1 name
HKEYS user:1
HVALS user:1
```

#### 3.3 Lists
Las lists son colecciones ordenadas de strings. Son ideales para implementar colas, stacks y timelines.

```bash
# Comandos básicos
LPUSH key value    # Agregar al inicio
RPUSH key value    # Agregar al final
LPOP key           # Remover del inicio
RPOP key           # Remover del final
LRANGE key start stop
LLEN key
LINDEX key index

# Ejemplo: Timeline de posts
LPUSH user:1:posts "Mi primer post"
LPUSH user:1:posts "Segundo post"
LPUSH user:1:posts "Tercer post"
LRANGE user:1:posts 0 -1
LLEN user:1:posts
LINDEX user:1:posts 1
```

#### 3.4 Sets
Los sets son colecciones no ordenadas de strings únicos. Son ideales para tags, amigos, y relaciones.

```bash
# Comandos básicos
SADD key member
SREM key member
SMEMBERS key
SISMEMBER key member
SCARD key
SINTER key1 key2    # Intersección
SUNION key1 key2    # Unión
SDIFF key1 key2     # Diferencia

# Ejemplo: Hobbies de usuario
SADD user:1:hobbies "música"
SADD user:1:hobbies "deportes"
SADD user:1:hobbies "lectura"
SADD user:1:hobbies "cocina"
SMEMBERS user:1:hobbies
SISMEMBER user:1:hobbies "música"
SCARD user:1:hobbies
```

#### 3.5 Sorted Sets
Los sorted sets son sets donde cada miembro tiene una puntuación asociada. Son ideales para rankings y leaderboards.

```bash
# Comandos básicos
ZADD key score member
ZRANGE key start stop [WITHSCORES]
ZREVRANGE key start stop [WITHSCORES]
ZSCORE key member
ZRANK key member
ZCARD key

# Ejemplo: Leaderboard de puntuaciones
ZADD leaderboard 100 "Juan"
ZADD leaderboard 85 "María"
ZADD leaderboard 120 "Carlos"
ZADD leaderboard 95 "Ana"
ZREVRANGE leaderboard 0 -1 WITHSCORES
ZRANK leaderboard "María"
ZSCORE leaderboard "Carlos"
```

### 4. Sistema de Caché

#### 4.1 Conceptos de Caché
El caché es una técnica que almacena datos frecuentemente accedidos en memoria rápida para reducir el tiempo de acceso.

#### 4.2 Patrones de Caché

##### Cache-Aside (Lazy Loading)
```bash
# Pseudocódigo del patrón
function getUser(userId) {
    # Intentar obtener del caché
    user = redis.GET("user:" + userId)
    
    if (user == null) {
        # Si no está en caché, obtener de BD
        user = database.getUser(userId)
        
        # Guardar en caché
        redis.SETEX("user:" + userId, 3600, user)
    }
    
    return user
}
```

##### Write-Through
```bash
# Pseudocódigo del patrón
function updateUser(userId, userData) {
    # Actualizar en BD
    database.updateUser(userId, userData)
    
    # Actualizar caché inmediatamente
    redis.SETEX("user:" + userId, 3600, userData)
}
```

##### Write-Behind
```bash
# Pseudocódigo del patrón
function updateUser(userId, userData) {
    # Actualizar caché inmediatamente
    redis.SETEX("user:" + userId, 3600, userData)
    
    # Encolar actualización de BD
    queue.add({
        type: "UPDATE_USER",
        userId: userId,
        data: userData
    })
}
```

#### 4.3 Estrategias de Expiración
```bash
# Expiración por tiempo
SETEX key seconds value
EXPIRE key seconds
PEXPIRE key milliseconds

# Expiración por timestamp
EXPIREAT key timestamp
PEXPIREAT key milliseconds-timestamp

# Ejemplos
SETEX session:123 3600 "user_data"
EXPIRE user:456 7200  # 2 horas
PEXPIRE temp:789 5000 # 5 segundos
```

#### 4.4 Políticas de Evicción
```bash
# Configurar política de evicción
CONFIG SET maxmemory-policy allkeys-lru

# Políticas disponibles
# noeviction: No evict (error si no hay memoria)
# allkeys-lru: Evict least recently used
# volatile-lru: Evict least recently used (solo keys con TTL)
# allkeys-random: Evict random keys
# volatile-random: Evict random keys (solo keys con TTL)
# volatile-ttl: Evict keys with shortest TTL
```

### 5. Pub/Sub (Publicación/Suscripción)

#### 5.1 Conceptos de Pub/Sub
Pub/Sub es un patrón de mensajería donde los publicadores envían mensajes a canales y los suscriptores reciben mensajes de esos canales.

#### 5.2 Comandos Básicos
```bash
# Suscribirse a un canal
SUBSCRIBE channel_name

# Suscribirse a múltiples canales
SUBSCRIBE channel1 channel2 channel3

# Suscribirse a patrones
PSUBSCRIBE pattern*

# Publicar mensaje
PUBLISH channel_name message

# Desuscribirse
UNSUBSCRIBE channel_name
PUNSUBSCRIBE pattern*
```

#### 5.3 Ejemplo de Chat
```bash
# Terminal 1: Suscribirse al canal "chat:general"
SUBSCRIBE chat:general

# Terminal 2: Publicar mensaje
PUBLISH chat:general "¡Hola a todos!"

# Terminal 3: Publicar otro mensaje
PUBLISH chat:general "¿Cómo están?"

# Terminal 1 recibirá ambos mensajes
```

#### 5.4 Implementación en Aplicaciones
```javascript
// Ejemplo con Node.js y redis
const redis = require('redis');

// Cliente suscriptor
const subscriber = redis.createClient();
subscriber.subscribe('notifications');

subscriber.on('message', (channel, message) => {
    console.log(`Mensaje recibido en ${channel}: ${message}`);
});

// Cliente publicador
const publisher = redis.createClient();
publisher.publish('notifications', 'Nueva notificación!');
```

### 6. Persistencia en Redis

#### 6.1 RDB (Redis Database)
RDB es un mecanismo de persistencia que guarda snapshots de la base de datos en archivos.

```bash
# Configuración RDB en redis.conf
save 900 1      # Guardar si hay al menos 1 cambio en 900 segundos
save 300 10     # Guardar si hay al menos 10 cambios en 300 segundos
save 60 10000   # Guardar si hay al menos 10000 cambios en 60 segundos

# Comandos manuales
SAVE            # Guardar síncronamente
BGSAVE          # Guardar en background
LASTSAVE        # Timestamp del último save
```

#### 6.2 AOF (Append Only File)
AOF registra cada comando de escritura en un archivo para reconstruir el estado.

```bash
# Configuración AOF en redis.conf
appendonly yes
appendfsync always    # Sincronizar cada comando
appendfsync everysec  # Sincronizar cada segundo
appendfsync no        # Sincronizar solo cuando Redis lo decida

# Comandos AOF
BGREWRITEAOF         # Reescribir AOF en background
```

#### 6.3 Híbrido RDB + AOF
```bash
# Configuración híbrida
save 900 1
appendonly yes
appendfsync everysec
aof-use-rdb-preamble yes
```

### 7. Transacciones y Pipeline

#### 7.1 Transacciones
Redis soporta transacciones básicas con los comandos MULTI, EXEC, DISCARD y WATCH.

```bash
# Ejemplo de transacción
MULTI
SET user:1:balance 100
DECR user:1:balance
INCR user:2:balance
EXEC

# Con WATCH para optimistic locking
WATCH user:1:balance
MULTI
SET user:1:balance 90
EXEC
```

#### 7.2 Pipeline
Pipeline permite enviar múltiples comandos sin esperar respuestas individuales.

```bash
# Ejemplo de pipeline
PIPELINE
SET key1 value1
SET key2 value2
GET key1
GET key2
EXEC
```

### 8. Clustering y Replicación

#### 8.1 Replicación Master-Slave
```bash
# Configurar slave en redis.conf
slaveof master_ip master_port
slave-read-only yes

# Comandos de replicación
INFO replication
ROLE
```

#### 8.2 Redis Cluster
```bash
# Crear cluster
redis-cli --cluster create 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002

# Conectar a cluster
redis-cli -c -p 7000
```

## 🛠️ Ejercicios Prácticos

### Ejercicio 1: Instalación y Configuración
**Objetivo**: Instalar Redis en tu sistema

**Pasos**:
1. Instalar Redis siguiendo las instrucciones oficiales
2. Configurar redis.conf con parámetros básicos
3. Iniciar el servicio Redis
4. Verificar la instalación con redis-cli
5. Probar comando PING

**Resultado esperado**: Redis funcionando en tu sistema

---

### Ejercicio 2: Estructuras de Datos Básicas
**Objetivo**: Dominar todas las estructuras de datos de Redis

**Pasos**:
1. Trabajar con strings (SET, GET, EXPIRE)
2. Crear hashes para perfiles de usuario
3. Implementar lists para timelines
4. Crear sets para tags y categorías
5. Implementar sorted sets para rankings

**Resultado esperado**: Dominio de todas las estructuras de datos

---

### Ejercicio 3: Sistema de Caché Básico
**Objetivo**: Implementar sistema de caché simple

**Pasos**:
1. Crear función de caché para usuarios
2. Implementar patrón Cache-Aside
3. Configurar expiración automática
4. Manejar casos de caché miss
5. Implementar invalidación de caché

**Resultado esperado**: Sistema de caché funcional

---

### Ejercicio 4: Sistema de Sesiones
**Objetivo**: Crear sistema de gestión de sesiones

**Pasos**:
1. Diseñar estructura de datos para sesiones
2. Implementar login/logout
3. Gestionar expiración de sesiones
4. Implementar renovación de sesiones
5. Crear sistema de múltiples dispositivos

**Resultado esperado**: Sistema de sesiones completo

---

### Ejercicio 5: Pub/Sub para Notificaciones
**Objetivo**: Implementar sistema de notificaciones en tiempo real

**Pasos**:
1. Crear canales para diferentes tipos de notificaciones
2. Implementar suscripción a canales
3. Crear sistema de publicación de mensajes
4. Manejar múltiples suscriptores
5. Implementar filtros de notificaciones

**Resultado esperado**: Sistema de notificaciones en tiempo real

---

### Ejercicio 6: Leaderboard y Rankings
**Objetivo**: Crear sistema de puntuaciones y rankings

**Pasos**:
1. Diseñar estructura de datos para puntuaciones
2. Implementar sistema de scoring
3. Crear rankings por diferentes criterios
4. Implementar paginación de rankings
5. Crear sistema de logros y badges

**Resultado esperado**: Sistema de rankings funcional

---

### Ejercicio 7: Sistema de Colas
**Objetivo**: Implementar sistema de colas con Redis

**Pasos**:
1. Crear colas de trabajo usando lists
2. Implementar productores y consumidores
3. Gestionar prioridades de tareas
4. Implementar retry logic
5. Crear monitoreo de colas

**Resultado esperado**: Sistema de colas robusto

---

### Ejercicio 8: Caché Distribuido
**Objetivo**: Implementar caché distribuido para múltiples instancias

**Pasos**:
1. Configurar múltiples instancias de Redis
2. Implementar estrategias de distribución
3. Gestionar consistencia entre instancias
4. Implementar fallback y failover
5. Crear monitoreo de caché distribuido

**Resultado esperado**: Caché distribuido funcional

---

### Ejercicio 9: Optimización de Rendimiento
**Objetivo**: Optimizar consultas y operaciones de Redis

**Pasos**:
1. Analizar patrones de uso de Redis
2. Optimizar estructuras de datos
3. Implementar pipeline para operaciones múltiples
4. Configurar políticas de evicción óptimas
5. Monitorear métricas de rendimiento

**Resultado esperado**: Sistema Redis optimizado

---

### Ejercicio 10: Proyecto Integrador
**Objetivo**: Crear sistema de caché para API completo

**Pasos**:
1. Diseñar arquitectura del sistema de caché
2. Implementar caché para diferentes endpoints
3. Crear sistema de invalidación inteligente
4. Implementar monitoreo y métricas
5. Crear documentación y tests

**Resultado esperado**: Sistema de caché para API completo

## 🎯 Proyecto del Módulo: Sistema de Caché para API

### Descripción
Crear un sistema completo de caché para una API que demuestre todos los conocimientos adquiridos sobre Redis.

### Funcionalidades Requeridas
- ✅ Caché para endpoints de usuarios
- ✅ Caché para endpoints de productos
- ✅ Sistema de invalidación automática
- ✅ Gestión de sesiones de usuario
- ✅ Sistema de notificaciones en tiempo real
- ✅ Monitoreo y métricas de caché
- ✅ Interfaz de administración

### Estructura del Sistema
```bash
# Estructura de claves de caché
users:{userId}           # Perfil de usuario
users:{userId}:sessions  # Sesiones activas
products:{productId}     # Información de producto
categories:{catId}       # Categorías
search:query:{hash}      # Resultados de búsqueda
notifications:{userId}   # Cola de notificaciones
```

### Tecnologías Utilizadas
- Redis Server
- Redis CLI
- Node.js/Python para implementación
- Redis client libraries
- Herramientas de monitoreo

### Entregables
1. Sistema de caché funcional
2. Documentación de la API
3. Scripts de configuración Redis
4. Tests de rendimiento
5. Manual de usuario

## 📝 Quiz de Autoevaluación

### Pregunta 1
¿Qué significa Redis?
- [ ] Remote Database System
- [ ] Remote Dictionary Server
- [ ] Remote Data Storage
- [ ] Remote Index System

### Pregunta 2
¿Cuál es la estructura de datos más básica en Redis?
- [ ] Hash
- [ ] String
- [ ] List
- [ ] Set

### Pregunta 3
¿Qué comando se usa para publicar mensajes en un canal?
- [ ] `SUBSCRIBE`
- [ ] `PUBLISH`
- [ ] `SEND`
- [ ] `POST`

### Pregunta 4
¿Cuál es el patrón de caché donde se actualiza la BD primero y luego el caché?
- [ ] Cache-Aside
- [ ] Write-Through
- [ ] Write-Behind
- [ ] Read-Through`

### Pregunta 5
¿Qué política de evicción elimina las claves menos usadas recientemente?
- [ ] `allkeys-random`
- [ ] `allkeys-lru`
- [ ] `volatile-ttl`
- [ ] `noeviction`

## 🔗 Enlaces y Recursos

### 📖 Documentación Oficial
- [Redis Documentation](https://redis.io/documentation)
- [Redis Commands](https://redis.io/commands)
- [Redis Tutorial](https://redis.io/topics/tutorial)

### 🎥 Tutoriales y Cursos
- [Redis University](https://university.redis.com/) (Gratuito)
- [Redis YouTube Channel](https://www.youtube.com/user/RedisLabs)

### 🛠️ Herramientas
- [Redis CLI](https://redis.io/topics/rediscli)
- [RedisInsight](https://redis.com/redis-enterprise/redis-insight/) (GUI)
- [Redis Commander](https://github.com/joeferner/redis-commander)

---

## 🚀 Próximo Módulo

**Siguiente**: [midLevel_1 - MongoDB Avanzado](../midLevel_1/README.md)

**Tema**: MongoDB avanzado, agregaciones, índices, transacciones, replicación y sharding

---

**¡Has completado el tercer módulo! Ahora dominas Redis y estás listo para MongoDB avanzado.** 🎉
