# Módulo MidLevel 3: Neo4j y Bases de Datos de Grafos

## Descripción del Módulo
En este módulo aprenderás sobre Neo4j, una base de datos de grafos líder que permite modelar y consultar relaciones complejas entre entidades. Es ideal para aplicaciones que requieren análisis de redes sociales, recomendaciones y navegación de relaciones complejas.

## Objetivos de Aprendizaje
- Comprender los conceptos fundamentales de las bases de datos de grafos
- Dominar el lenguaje de consulta Cypher
- Implementar modelos de datos basados en grafos
- Aplicar algoritmos de grafos para análisis
- Integrar Neo4j con aplicaciones .NET

## Contenido del Módulo

### 1. Fundamentos de las Bases de Datos de Grafos

#### ¿Qué es una Base de Datos de Grafos?
Una base de datos de grafos es un sistema de almacenamiento diseñado específicamente para almacenar y consultar datos que están conectados entre sí mediante relaciones. Los datos se representan como nodos (entidades) y relaciones (conexiones entre entidades).

#### Ventajas de las Bases de Datos de Grafos
- **Relaciones Nativas**: Las relaciones son ciudadanos de primera clase
- **Consultas Complejas**: Fácil navegación entre entidades relacionadas
- **Escalabilidad**: Manejo eficiente de consultas de relaciones
- **Flexibilidad**: Fácil evolución del esquema
- **Performance**: Consultas rápidas para relaciones complejas

#### Casos de Uso Ideales
- Redes sociales y análisis de relaciones
- Sistemas de recomendación
- Análisis de fraudes y seguridad
- Logística y routing
- Análisis de redes neuronales

### 2. Instalación y Configuración de Neo4j

#### Instalación de Neo4j Desktop
```bash
# Descargar Neo4j Desktop desde
# https://neo4j.com/download/

# O usar Docker
docker run \
    --name neo4j \
    -p 7474:7474 -p 7687:7687 \
    -e NEO4J_AUTH=neo4j/password \
    -e NEO4J_PLUGINS='["apoc"]' \
    neo4j:5.15
```

#### Configuración Básica
```properties
# neo4j.conf
dbms.default_database=neo4j
dbms.connector.bolt.enabled=true
dbms.connector.bolt.listen_address=:7687
dbms.connector.http.enabled=true
dbms.connector.http.listen_address=:7474
dbms.security.auth_enabled=true
```

#### Verificar Instalación
```bash
# Acceder a Neo4j Browser
http://localhost:7474

# Usuario: neo4j
# Contraseña: password
```

### 3. Conceptos Fundamentales

#### Nodos (Nodes)
Los nodos representan entidades en el grafo. Cada nodo puede tener propiedades.

```cypher
// Crear un nodo simple
CREATE (m:Musician {name: "Carlos Santana", age: 75})

// Crear un nodo con múltiples propiedades
CREATE (m:Musician {
    name: "Alicia Keys",
    age: 42,
    genre: "R&B",
    instruments: ["piano", "vocals"]
})
```

#### Relaciones (Relationships)
Las relaciones conectan nodos y pueden tener propiedades.

```cypher
// Crear una relación simple
CREATE (carlos:Musician {name: "Carlos Santana"})
CREATE (guitar:Instrument {name: "Guitar"})
CREATE (carlos)-[:PLAYS]->(guitar)

// Relación con propiedades
CREATE (carlos)-[:PLAYS {since: 1960, proficiency: "Expert"}]->(guitar)
```

#### Etiquetas (Labels)
Las etiquetas agrupan nodos por tipo.

```cypher
// Aplicar múltiples etiquetas
CREATE (m:Musician:Artist:Person {
    name: "John Mayer",
    age: 45
})
```

### 4. Operaciones CRUD Básicas

#### Crear Nodos
```cypher
// Crear múltiples nodos
CREATE (m1:Musician {name: "Ed Sheeran", age: 32})
CREATE (m2:Musician {name: "Taylor Swift", age: 33})
CREATE (m3:Musician {name: "Bruno Mars", age: 37})

// Crear nodos con relaciones
CREATE (ed:Musician {name: "Ed Sheeran"})
CREATE (guitar:Instrument {name: "Acoustic Guitar"})
CREATE (vocals:Instrument {name: "Vocals"})
CREATE (ed)-[:PLAYS]->(guitar)
CREATE (ed)-[:PLAYS]->(vocals)
```

#### Leer Nodos
```cypher
// Obtener todos los músicos
MATCH (m:Musician) RETURN m

// Obtener músicos con filtros
MATCH (m:Musician)
WHERE m.age > 30
RETURN m.name, m.age

// Obtener músicos y sus instrumentos
MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
RETURN m.name, collect(i.name) as instruments
```

#### Actualizar Nodos
```cypher
// Actualizar propiedades
MATCH (m:Musician {name: "Carlos Santana"})
SET m.age = 76, m.genre = "Rock Latino"

// Agregar propiedades
MATCH (m:Musician {name: "Alicia Keys"})
SET m.awards = ["Grammy", "Billboard"]
```

#### Eliminar Nodos
```cypher
// Eliminar nodo y sus relaciones
MATCH (m:Musician {name: "Test Musician"})
DETACH DELETE m

// Eliminar solo relaciones
MATCH (m:Musician {name: "Carlos Santana"})-[r:PLAYS]->(i:Instrument)
DELETE r
```

### 5. Consultas con Cypher

#### Consultas Básicas
```cypher
// Encontrar músicos que tocan guitarra
MATCH (m:Musician)-[:PLAYS]->(i:Instrument {name: "Guitar"})
RETURN m.name

// Encontrar músicos por género
MATCH (m:Musician)
WHERE m.genre = "Rock"
RETURN m.name, m.age

// Contar músicos por instrumento
MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
RETURN i.name, count(m) as musician_count
ORDER BY musician_count DESC
```

#### Consultas con Relaciones
```cypher
// Encontrar músicos que tocan múltiples instrumentos
MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
WITH m, count(i) as instrument_count
WHERE instrument_count > 1
RETURN m.name, instrument_count

// Encontrar colaboraciones entre músicos
MATCH (m1:Musician)-[:COLLABORATED_WITH]->(m2:Musician)
RETURN m1.name, m2.name

// Encontrar músicos que tocan el mismo instrumento
MATCH (m1:Musician)-[:PLAYS]->(i:Instrument)<-[:PLAYS]-(m2:Musician)
WHERE m1 <> m2
RETURN m1.name, m2.name, i.name
```

#### Consultas con Agregaciones
```cypher
// Promedio de edad por género
MATCH (m:Musician)
RETURN m.genre, avg(m.age) as avg_age

// Top 5 instrumentos más populares
MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
RETURN i.name, count(m) as popularity
ORDER BY popularity DESC
LIMIT 5

// Distribución de edades
MATCH (m:Musician)
RETURN 
    CASE 
        WHEN m.age < 25 THEN '18-24'
        WHEN m.age < 35 THEN '25-34'
        WHEN m.age < 45 THEN '35-44'
        ELSE '45+'
    END as age_group,
    count(m) as count
ORDER BY age_group
```

### 6. Relaciones Avanzadas

#### Relaciones con Propiedades
```cypher
// Relación con propiedades temporales
CREATE (m:Musician {name: "Beyoncé"})
CREATE (v:Venue {name: "Madison Square Garden"})
CREATE (m)-[:PERFORMED_AT {
    date: date('2023-06-15'),
    duration: 120,
    audience: 20000
}]->(v)

// Relación con propiedades de calificación
CREATE (m1:Musician {name: "Producer A"})
CREATE (m2:Musician {name: "Artist B"})
CREATE (m1)-[:PRODUCED {
    rating: 4.5,
    year: 2023,
    genre: "Pop"
}]->(m2)
```

#### Relaciones Bidireccionales
```cypher
// Relación de amistad bidireccional
CREATE (m1:Musician {name: "Friend A"})
CREATE (m2:Musician {name: "Friend B"})
CREATE (m1)-[:FRIENDS_WITH]->(m2)
CREATE (m2)-[:FRIENDS_WITH]->(m1)

// O usar una sola relación
CREATE (m1)-[:FRIENDS_WITH]-(m2)
```

### 7. Algoritmos de Grafos

#### Algoritmos de Centralidad
```cypher
// Grado de centralidad (número de conexiones)
MATCH (m:Musician)
RETURN m.name, size((m)-[:PLAYS]-()) as degree
ORDER BY degree DESC

// Betweenness centrality (intermediario)
CALL gds.betweenness.stream('musicians')
YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name as name, score
ORDER BY score DESC
```

#### Algoritmos de Comunidad
```cypher
// Detectar comunidades por instrumento
MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
WITH m, collect(i.name) as instruments
RETURN m.name, instruments

// Louvain community detection
CALL gds.louvain.stream('musicians')
YIELD nodeId, communityId
RETURN gds.util.asNode(nodeId).name as name, communityId
ORDER BY communityId
```

#### Algoritmos de Pathfinding
```cypher
// Camino más corto entre dos músicos
MATCH path = shortestPath(
    (m1:Musician {name: "Carlos Santana"})-[*]-(m2:Musician {name: "John Mayer"})
)
RETURN path

// Todos los caminos de longitud 2
MATCH path = (m1:Musician {name: "Carlos Santana"})-[*1..2]-(m2:Musician)
WHERE m1 <> m2
RETURN m2.name, length(path) as distance
```

### 8. Optimización y Rendimiento

#### Índices
```cypher
// Crear índice en propiedad
CREATE INDEX musician_name_index FOR (m:Musician) ON (m.name)

// Crear índice compuesto
CREATE INDEX musician_age_genre_index FOR (m:Musician) ON (m.age, m.genre)

// Crear índice de texto completo
CALL db.index.fulltext.createNodeIndex("musician_search", ["Musician"], ["name", "genre"])

// Buscar con índice de texto completo
CALL db.index.fulltext.queryNodes("musician_search", "rock guitar")
YIELD node, score
RETURN node.name, score
ORDER BY score DESC
```

#### Constraints
```cypher
// Constraint de unicidad
CREATE CONSTRAINT musician_name_unique FOR (m:Musician) REQUIRE m.name IS UNIQUE

// Constraint de existencia
CREATE CONSTRAINT musician_age_exists FOR (m:Musician) REQUIRE m.age IS NOT NULL
```

#### Query Optimization
```cypher
// Usar EXPLAIN para analizar consultas
EXPLAIN MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
WHERE m.age > 30
RETURN m.name, i.name

// Usar PROFILE para medir rendimiento
PROFILE MATCH (m:Musician)-[:PLAYS]->(i:Instrument)
WHERE m.age > 30
RETURN m.name, i.name
```

### 9. Integración con .NET

#### Instalación del Driver
```bash
dotnet add package Neo4j.Driver
```

#### Configuración del Driver
```csharp
using Neo4j.Driver;

var driver = GraphDatabase.Driver(
    "neo4j://localhost:7687",
    AuthTokens.Basic("neo4j", "password")
);
```

#### Operaciones Básicas
```csharp
// Crear sesión y ejecutar consulta
using var session = driver.AsyncSession();

var result = await session.ExecuteReadAsync(async tx =>
{
    var cursor = await tx.RunAsync(
        "MATCH (m:Musician) RETURN m.name as name LIMIT 10"
    );
    
    var records = await cursor.ToListAsync();
    return records.Select(r => r["name"].As<string>()).ToList();
});

// Crear músico
await session.ExecuteWriteAsync(async tx =>
{
    await tx.RunAsync(
        "CREATE (m:Musician {name: $name, age: $age})",
        new { name = "New Artist", age = 25 }
    );
});
```

#### Modelos de Datos
```csharp
public class Musician
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string Genre { get; set; }
    public List<string> Instruments { get; set; }
}

// Mapear resultado a objeto
var musicians = await session.ExecuteReadAsync(async tx =>
{
    var cursor = await tx.RunAsync(
        "MATCH (m:Musician) RETURN m"
    );
    
    var records = await cursor.ToListAsync();
    return records.Select(r => 
    {
        var node = r["m"].As<INode>();
        return new Musician
        {
            Name = node.Properties["name"].As<string>(),
            Age = node.Properties["age"].As<int>(),
            Genre = node.Properties["genre"].As<string>()
        };
    }).ToList();
});
```

### 10. Casos de Uso Avanzados

#### Sistema de Recomendaciones
```cypher
// Recomendar músicos similares
MATCH (m1:Musician {name: "Carlos Santana"})-[:PLAYS]->(i:Instrument)
MATCH (m2:Musician)-[:PLAYS]->(i)
WHERE m2 <> m1
WITH m2, count(i) as common_instruments
ORDER BY common_instruments DESC
RETURN m2.name, common_instruments
LIMIT 5

// Recomendar colaboraciones
MATCH (m1:Musician {name: "Artist A"})-[:PLAYS]->(i:Instrument)
MATCH (m2:Musician)-[:PLAYS]->(i)
WHERE m2 <> m1 AND NOT (m1)-[:COLLABORATED_WITH]-(m2)
WITH m2, count(i) as compatibility
ORDER BY compatibility DESC
RETURN m2.name, compatibility
LIMIT 3
```

#### Análisis de Redes Sociales
```cypher
// Influencers en la red
MATCH (m:Musician)
WITH m, size((m)-[:FOLLOWS]-()) as followers
ORDER BY followers DESC
RETURN m.name, followers
LIMIT 10

// Grupos de músicos conectados
MATCH (m1:Musician)-[:FOLLOWS]-(m2:Musician)
WHERE m1 <> m2
WITH collect(DISTINCT m1) + collect(DISTINCT m2) as musicians
UNWIND musicians as m
RETURN m.name, size(musicians) as group_size
```

## Ejercicios Prácticos

### Ejercicio 1: Configuración Inicial
Configura Neo4j en tu máquina local y crea tu primera base de datos de grafos.

### Ejercicio 2: Modelo de Datos Musical
Crea un modelo de datos para músicos, instrumentos, géneros y relaciones.

### Ejercicio 3: Operaciones CRUD
Implementa operaciones CRUD completas para gestionar músicos y sus relaciones.

### Ejercicio 4: Consultas Básicas
Escribe consultas Cypher para encontrar músicos por diferentes criterios.

### Ejercicio 5: Relaciones Avanzadas
Crea relaciones complejas con propiedades y múltiples tipos de conexiones.

### Ejercicio 6: Algoritmos de Grafos
Implementa algoritmos de centralidad y detección de comunidades.

### Ejercicio 7: Sistema de Recomendaciones
Construye un sistema básico de recomendaciones basado en similitudes.

### Ejercicio 8: Análisis de Redes
Analiza la estructura de una red social de músicos.

### Ejercicio 9: Optimización
Optimiza consultas usando índices y constraints.

### Ejercicio 10: Integración con .NET
Crea una aplicación .NET que se conecte a Neo4j.

## Proyecto del Módulo

### Red Social de Músicos
Construye una red social completa para músicos que incluya:
- Perfiles de músicos con instrumentos y géneros
- Sistema de seguimiento y amistades
- Recomendaciones basadas en similitudes
- Análisis de redes y comunidades
- API REST para integración

## Evaluación

### Criterios de Evaluación
- Configuración correcta de Neo4j
- Implementación de modelos de datos basados en grafos
- Dominio del lenguaje Cypher
- Aplicación de algoritmos de grafos
- Optimización de consultas
- Integración con aplicaciones .NET

### Preguntas de Evaluación
1. ¿Cuándo es apropiado usar una base de datos de grafos?
2. ¿Cómo optimizarías una consulta que encuentra caminos largos?
3. ¿Qué algoritmos de grafos son más útiles para recomendaciones?
4. ¿Cómo manejarías la escalabilidad en Neo4j?

## Recursos Adicionales

### Documentación Oficial
- [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/current/)
- [Neo4j .NET Driver](https://neo4j.com/docs/driver-manual/current/)

### Herramientas
- Neo4j Browser para consultas interactivas
- Neo4j Bloom para visualización
- APOC procedures para funcionalidades avanzadas

### Próximos Pasos
En el siguiente módulo aprenderás sobre Cassandra y bases de datos de columnas para manejar grandes volúmenes de datos con alta disponibilidad.
