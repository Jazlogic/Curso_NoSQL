# Módulo Senior 1: Cassandra y Bases de Datos de Columnas

## Descripción del Módulo
En este módulo avanzado aprenderás sobre Apache Cassandra, una base de datos distribuida de columnas diseñada para manejar grandes volúmenes de datos con alta disponibilidad y escalabilidad horizontal. Es ideal para aplicaciones que requieren alta throughput de escritura y distribución global.

## Objetivos de Aprendizaje
- Comprender la arquitectura distribuida de Cassandra
- Dominar el modelo de datos basado en columnas
- Implementar estrategias de particionado y replicación
- Aplicar técnicas de optimización para alta disponibilidad
- Diseñar esquemas optimizados para consultas específicas

## Contenido del Módulo

### 1. Arquitectura de Cassandra

#### ¿Qué es Apache Cassandra?
Apache Cassandra es una base de datos distribuida NoSQL diseñada para manejar grandes cantidades de datos en múltiples servidores y centros de datos. Está optimizada para alta disponibilidad y escalabilidad horizontal.

#### Características Principales
- **Distribuida**: Los datos se distribuyen automáticamente entre múltiples nodos
- **Sin Punto Único de Falla**: Todos los nodos son iguales
- **Escalabilidad Lineal**: Agregar nodos aumenta la capacidad proporcionalmente
- **Alta Disponibilidad**: Replicación automática de datos
- **Consistencia Eventual**: Modelo de consistencia flexible

#### Arquitectura de Anillo
```
                    Nodo A (Token: 0-100)
                   /                    \
                  /                      \
            Nodo B                    Nodo C
         (Token: 101-200)          (Token: 201-300)
                  \                      /
                   \                    /
                    Nodo D (Token: 301-400)
```

### 2. Instalación y Configuración

#### Instalación de Cassandra
```bash
# Descargar Cassandra
wget https://archive.apache.org/dist/cassandra/4.1.3/apache-cassandra-4.1.3-bin.tar.gz

# Extraer y configurar
tar -xzf apache-cassandra-4.1.3-bin.tar.gz
cd apache-cassandra-4.1.3

# Iniciar Cassandra
bin/cassandra
```

#### Configuración del Cluster
```yaml
# cassandra.yaml
cluster_name: 'MussikonCluster'
num_tokens: 256
seed_provider:
  - class_name: org.apache.cassandra.locator.SimpleSeedProvider
    parameters:
      - seeds: "127.0.0.1"
listen_address: localhost
rpc_address: localhost
endpoint_snitch: SimpleSnitch
```

#### Verificar Instalación
```bash
# Conectar a Cassandra
bin/cqlsh

# Verificar estado del cluster
DESCRIBE CLUSTER;
```

### 3. Modelo de Datos

#### Keyspace
Un keyspace es el contenedor más alto en Cassandra, similar a una base de datos en sistemas relacionales.

```sql
-- Crear keyspace
CREATE KEYSPACE mussikon
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 3
};

-- Usar keyspace
USE mussikon;
```

#### Tablas
Las tablas en Cassandra están optimizadas para consultas específicas y siguen el principio de "query-first design".

```sql
-- Tabla para perfiles de músicos
CREATE TABLE musician_profiles (
    musician_id uuid,
    username text,
    email text,
    full_name text,
    bio text,
    location text,
    created_at timestamp,
    PRIMARY KEY (musician_id)
);

-- Tabla para búsquedas por username
CREATE TABLE musicians_by_username (
    username text,
    musician_id uuid,
    email text,
    full_name text,
    created_at timestamp,
    PRIMARY KEY (username)
);
```

#### Tipos de Datos
- **uuid**: Identificadores únicos universales
- **text**: Cadenas de texto
- **int**: Números enteros
- **bigint**: Números enteros grandes
- **timestamp**: Marcas de tiempo
- **list**: Listas de valores
- **set**: Conjuntos de valores únicos
- **map**: Mapeos clave-valor

### 4. Diseño de Esquemas

#### Principios de Diseño
1. **Query-First Design**: Diseñar tablas para consultas específicas
2. **Denormalización**: Duplicar datos para optimizar consultas
3. **Particionado Eficiente**: Distribuir datos uniformemente
4. **Ordenamiento**: Aprovechar el ordenamiento de clustering keys

#### Patrones de Diseño Comunes

##### Tabla de Eventos por Usuario
```sql
CREATE TABLE user_events (
    user_id uuid,
    event_date date,
    event_timestamp timestamp,
    event_type text,
    event_data text,
    PRIMARY KEY ((user_id, event_date), event_timestamp, event_type)
) WITH CLUSTERING ORDER BY (event_timestamp DESC, event_type ASC);
```

##### Tabla de Mensajes por Chat
```sql
CREATE TABLE chat_messages (
    chat_id uuid,
    message_date date,
    message_timestamp timestamp,
    message_id uuid,
    sender_id uuid,
    content text,
    PRIMARY KEY ((chat_id, message_date), message_timestamp, message_id)
) WITH CLUSTERING ORDER BY (message_timestamp DESC, message_id ASC);
```

##### Tabla de Notificaciones
```sql
CREATE TABLE user_notifications (
    user_id uuid,
    notification_date date,
    notification_timestamp timestamp,
    notification_id uuid,
    type text,
    title text,
    message text,
    read boolean,
    PRIMARY KEY ((user_id, notification_date), notification_timestamp, notification_id)
) WITH CLUSTERING ORDER BY (notification_timestamp DESC, notification_id ASC);
```

### 5. Operaciones CRUD

#### Inserción de Datos
```sql
-- Insertar perfil de músico
INSERT INTO musician_profiles (
    musician_id, username, email, full_name, bio, location, created_at
) VALUES (
    uuid(), 'carlos_santana', 'carlos@santana.com', 
    'Carlos Santana', 'Legendary guitarist', 'San Francisco', 
    toTimestamp(now())
);

-- Insertar en tabla de búsqueda
INSERT INTO musicians_by_username (
    username, musician_id, email, full_name, created_at
) VALUES (
    'carlos_santana', uuid(), 'carlos@santana.com', 
    'Carlos Santana', toTimestamp(now())
);
```

#### Consultas
```sql
-- Obtener perfil por ID
SELECT * FROM musician_profiles WHERE musician_id = ?;

-- Obtener músico por username
SELECT * FROM musicians_by_username WHERE username = ?;

-- Obtener eventos de usuario
SELECT * FROM user_events 
WHERE user_id = ? AND event_date = ? 
ORDER BY event_timestamp DESC;
```

#### Actualización
```sql
-- Actualizar perfil
UPDATE musician_profiles 
SET bio = 'Updated bio', location = 'New York'
WHERE musician_id = ?;

-- Actualizar notificación como leída
UPDATE user_notifications 
SET read = true
WHERE user_id = ? AND notification_date = ? 
  AND notification_timestamp = ? AND notification_id = ?;
```

#### Eliminación
```sql
-- Eliminar perfil
DELETE FROM musician_profiles WHERE musician_id = ?;

-- Eliminar notificación específica
DELETE FROM user_notifications 
WHERE user_id = ? AND notification_date = ? 
  AND notification_timestamp = ? AND notification_id = ?;
```

### 6. Particionado y Replicación

#### Particionado
El particionado determina cómo se distribuyen los datos entre los nodos del cluster.

```sql
-- Tabla con particionado por región
CREATE TABLE musicians_by_region (
    region text,
    musician_id uuid,
    username text,
    full_name text,
    instruments list<text>,
    rating float,
    PRIMARY KEY (region, musician_id)
);

-- Tabla con particionado por fecha
CREATE TABLE events_by_date (
    event_date date,
    event_id uuid,
    event_type text,
    event_data text,
    PRIMARY KEY (event_date, event_id)
);
```

#### Estrategias de Replicación

##### SimpleStrategy
```sql
CREATE KEYSPACE simple_keyspace
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 3
};
```

##### NetworkTopologyStrategy
```sql
CREATE KEYSPACE network_keyspace
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'datacenter1': 3,
    'datacenter2': 2
};
```

### 7. Consultas Avanzadas

#### Consultas con Filtros
```sql
-- Filtrar por clustering keys
SELECT * FROM user_events 
WHERE user_id = ? AND event_date = ? 
  AND event_timestamp > ?;

-- Filtrar por múltiples condiciones
SELECT * FROM chat_messages 
WHERE chat_id = ? AND message_date = ? 
  AND message_timestamp > ? AND sender_id = ?;
```

#### Consultas con Agregaciones
```sql
-- Contar eventos por tipo
SELECT event_type, COUNT(*) 
FROM user_events 
WHERE user_id = ? AND event_date = ?
GROUP BY event_type;

-- Promedio de rating por región
SELECT region, AVG(rating) 
FROM musicians_by_region 
GROUP BY region;
```

#### Consultas con Paginación
```sql
-- Primera página
SELECT * FROM chat_messages 
WHERE chat_id = ? AND message_date = ? 
ORDER BY message_timestamp DESC 
LIMIT 20;

-- Página siguiente (usando el último timestamp)
SELECT * FROM chat_messages 
WHERE chat_id = ? AND message_date = ? 
  AND message_timestamp < ? 
ORDER BY message_timestamp DESC 
LIMIT 20;
```

### 8. Optimización de Rendimiento

#### Índices Secundarios
```sql
-- Crear índice en columna no particionada
CREATE INDEX ON musician_profiles (location);

-- Crear índice en columna de clustering
CREATE INDEX ON user_events (event_type);

-- Consulta usando índice
SELECT * FROM musician_profiles WHERE location = 'San Francisco';
```

#### Materialized Views
```sql
-- Crear vista materializada
CREATE MATERIALIZED VIEW musicians_by_instrument AS
SELECT instrument, musician_id, username, full_name
FROM musician_profiles
WHERE instrument IS NOT NULL AND musician_id IS NOT NULL
PRIMARY KEY (instrument, musician_id);

-- Consultar vista materializada
SELECT * FROM musicians_by_instrument WHERE instrument = 'guitar';
```

#### TTL (Time To Live)
```sql
-- Insertar con TTL
INSERT INTO user_sessions (
    session_id, user_id, created_at, data
) VALUES (?, ?, toTimestamp(now()), ?) USING TTL 3600;

-- Verificar TTL restante
SELECT TTL(data) FROM user_sessions WHERE session_id = ?;
```

### 9. Monitoreo y Mantenimiento

#### Monitoreo del Cluster
```sql
-- Estado de los nodos
SELECT * FROM system.peers;

-- Estado de las tablas
SELECT keyspace_name, table_name, bloom_filter_fp_chance 
FROM system_schema.tables;

-- Métricas de rendimiento
SELECT * FROM system.local;
```

#### Compaction y Limpieza
```sql
-- Forzar compactación
ALTER TABLE user_events WITH compaction = {
    'class': 'LeveledCompactionStrategy',
    'sstable_size_in_mb': 160
};

-- Limpiar datos expirados
nodetool cleanup;
```

#### Backup y Restauración
```bash
# Crear snapshot
nodetool snapshot mussikon

# Restaurar desde snapshot
sstableloader /path/to/snapshot
```

### 10. Integración con .NET

#### Instalación del Driver
```bash
dotnet add package CassandraCSharpDriver
```

#### Configuración del Cliente
```csharp
using Cassandra;

var cluster = Cluster.Builder()
    .AddContactPoint("localhost")
    .Build();

var session = cluster.Connect("mussikon");
```

#### Operaciones Básicas
```csharp
// Preparar statement
var insertStatement = session.Prepare(
    "INSERT INTO musician_profiles (musician_id, username, email, full_name) VALUES (?, ?, ?, ?)"
);

// Ejecutar inserción
var boundStatement = insertStatement.Bind(
    Guid.NewGuid(), "john_doe", "john@example.com", "John Doe"
);
session.Execute(boundStatement);

// Consulta
var rowSet = session.Execute("SELECT * FROM musician_profiles WHERE username = ?", "john_doe");
foreach (var row in rowSet)
{
    var username = row.GetValue<string>("username");
    var fullName = row.GetValue<string>("full_name");
    Console.WriteLine($"Username: {username}, Name: {fullName}");
}
```

#### Modelos de Datos
```csharp
public class MusicianProfile
{
    public Guid MusicianId { get; set; }
    public string Username { get; set; }
    public string Email { get; set; }
    public string FullName { get; set; }
    public string Bio { get; set; }
    public string Location { get; set; }
    public DateTime CreatedAt { get; set; }
}

// Mapear resultado a objeto
var rowSet = session.Execute("SELECT * FROM musician_profiles");
var profiles = rowSet.Select(row => new MusicianProfile
{
    MusicianId = row.GetValue<Guid>("musician_id"),
    Username = row.GetValue<string>("username"),
    Email = row.GetValue<string>("email"),
    FullName = row.GetValue<string>("full_name"),
    Bio = row.GetValue<string>("bio"),
    Location = row.GetValue<string>("location"),
    CreatedAt = row.GetValue<DateTime>("created_at")
}).ToList();
```

## Ejercicios Prácticos

### Ejercicio 1: Configuración del Cluster
Configura un cluster de Cassandra de 3 nodos en tu entorno local.

### Ejercicio 2: Diseño de Esquemas
Diseña esquemas optimizados para diferentes tipos de consultas en una plataforma musical.

### Ejercicio 3: Operaciones CRUD
Implementa operaciones CRUD completas para gestionar perfiles de músicos.

### Ejercicio 4: Consultas Avanzadas
Escribe consultas complejas con filtros, agregaciones y paginación.

### Ejercicio 5: Particionado y Replicación
Configura diferentes estrategias de replicación y analiza su impacto.

### Ejercicio 6: Optimización de Rendimiento
Implementa índices secundarios y vistas materializadas para optimizar consultas.

### Ejercicio 7: Monitoreo y Mantenimiento
Configura herramientas de monitoreo y realiza tareas de mantenimiento.

### Ejercicio 8: Backup y Restauración
Implementa estrategias de backup y restauración para el cluster.

### Ejercicio 9: Integración con .NET
Crea una aplicación .NET que se conecte a Cassandra.

### Ejercicio 10: Sistema Completo
Construye un sistema completo de gestión de músicos con Cassandra.

## Proyecto del Módulo

### Plataforma de Gestión Musical Distribuida
Construye una plataforma completa que incluya:
- Gestión de perfiles de músicos
- Sistema de eventos y notificaciones
- Chat en tiempo real
- Análisis de métricas
- API REST distribuida

## Evaluación

### Criterios de Evaluación
- Configuración correcta del cluster de Cassandra
- Diseño de esquemas optimizados
- Implementación de operaciones CRUD
- Optimización de consultas y rendimiento
- Monitoreo y mantenimiento del cluster
- Integración con aplicaciones .NET

### Preguntas de Evaluación
1. ¿Cuándo es apropiado usar Cassandra en lugar de otras bases de datos?
2. ¿Cómo optimizarías un esquema para consultas específicas?
3. ¿Qué estrategias usarías para manejar la consistencia eventual?
4. ¿Cómo escalarías un cluster de Cassandra globalmente?

## Recursos Adicionales

### Documentación Oficial
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/)
- [DataStax .NET Driver](https://docs.datastax.com/en/developer/csharp-driver/)

### Herramientas
- cqlsh para consultas interactivas
- nodetool para administración
- OpsCenter para monitoreo visual

### Próximos Pasos
En el siguiente módulo aprenderás sobre arquitecturas híbridas NoSQL y cómo combinar múltiples tipos de bases de datos para optimizar diferentes aspectos de una aplicación.
