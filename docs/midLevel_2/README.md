# Módulo MidLevel 2: Elasticsearch y Búsqueda Avanzada

## Descripción del Módulo
En este módulo aprenderás sobre Elasticsearch, un motor de búsqueda y análisis distribuido que es fundamental para aplicaciones que requieren búsquedas complejas y análisis en tiempo real.

## Objetivos de Aprendizaje
- Comprender los conceptos fundamentales de Elasticsearch
- Dominar la creación y gestión de índices
- Implementar búsquedas avanzadas y agregaciones
- Aplicar técnicas de optimización de rendimiento
- Integrar Elasticsearch con aplicaciones .NET

## Contenido del Módulo

### 1. Fundamentos de Elasticsearch

#### ¿Qué es Elasticsearch?
Elasticsearch es un motor de búsqueda distribuido basado en Apache Lucene. Está diseñado para manejar grandes volúmenes de datos y proporcionar búsquedas rápidas y escalables.

#### Características Principales
- **Distribuido**: Los datos se distribuyen automáticamente entre múltiples nodos
- **RESTful**: API HTTP simple y fácil de usar
- **Schema-free**: Los documentos se indexan automáticamente
- **Real-time**: Búsquedas y actualizaciones en tiempo real
- **Analytics**: Capacidades avanzadas de agregación y análisis

#### Arquitectura Básica
```
Cluster
├── Node (Master)
├── Node (Data)
└── Node (Data)
    ├── Index
    │   ├── Shard (Primary)
    │   └── Shard (Replica)
    └── Index
        ├── Shard (Primary)
        └── Shard (Replica)
```

### 2. Instalación y Configuración

#### Instalación de Elasticsearch
```bash
# Descargar Elasticsearch
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.11.0-windows-x86_64.zip

# Extraer y ejecutar
elasticsearch.bat
```

#### Configuración Básica
```yaml
# elasticsearch.yml
cluster.name: mussikon-cluster
node.name: node-1
path.data: ./data
path.logs: ./logs
network.host: localhost
http.port: 9200
discovery.type: single-node
xpack.security.enabled: false
```

#### Verificar Instalación
```bash
curl -X GET "localhost:9200"
```

### 3. Conceptos Fundamentales

#### Índices
Un índice es una colección de documentos que comparten características similares.

```json
// Crear índice
PUT /musicians
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "instruments": { "type": "keyword" },
      "location": { "type": "geo_point" },
      "rating": { "type": "float" }
    }
  }
}
```

#### Documentos
Los documentos son objetos JSON que se almacenan en los índices.

```json
// Insertar documento
POST /musicians/_doc
{
  "name": "Carlos Santana",
  "instruments": ["guitar", "electric guitar"],
  "location": {
    "lat": 37.7749,
    "lon": -122.4194
  },
  "rating": 4.8,
  "genres": ["rock", "latin", "blues"],
  "experience_years": 50
}
```

#### Tipos de Datos
- **text**: Para búsquedas de texto completo
- **keyword**: Para filtros y agregaciones exactas
- **long**: Números enteros grandes
- **float**: Números decimales
- **date**: Fechas y timestamps
- **geo_point**: Coordenadas geográficas
- **nested**: Para objetos anidados complejos

### 4. Operaciones CRUD Básicas

#### Crear Documento
```json
POST /musicians/_doc
{
  "name": "Alicia Keys",
  "instruments": ["piano", "vocals"],
  "location": {
    "lat": 40.7128,
    "lon": -74.0060
  },
  "rating": 4.9,
  "genres": ["r&b", "soul", "pop"],
  "experience_years": 25
}
```

#### Obtener Documento
```json
GET /musicians/_doc/{id}
```

#### Actualizar Documento
```json
POST /musicians/_update/{id}
{
  "doc": {
    "rating": 5.0,
    "experience_years": 26
  }
}
```

#### Eliminar Documento
```json
DELETE /musicians/_doc/{id}
```

### 5. Búsquedas Básicas

#### Búsqueda Simple
```json
GET /musicians/_search
{
  "query": {
    "match": {
      "name": "carlos"
    }
  }
}
```

#### Búsqueda con Filtros
```json
GET /musicians/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "instruments": "guitar" } }
      ],
      "filter": [
        { "range": { "rating": { "gte": 4.5 } } }
      ]
    }
  }
}
```

#### Búsqueda Geográfica
```json
GET /musicians/_search
{
  "query": {
    "geo_distance": {
      "distance": "100km",
      "location": {
        "lat": 40.7128,
        "lon": -74.0060
      }
    }
  }
}
```

### 6. Agregaciones

#### Agregación de Términos
```json
GET /musicians/_search
{
  "size": 0,
  "aggs": {
    "instrument_count": {
      "terms": {
        "field": "instruments"
      }
    }
  }
}
```

#### Agregación de Rango
```json
GET /musicians/_search
{
  "size": 0,
  "aggs": {
    "rating_ranges": {
      "range": {
        "field": "rating",
        "ranges": [
          { "from": 0, "to": 3.0 },
          { "from": 3.0, "to": 4.0 },
          { "from": 4.0, "to": 5.0 }
        ]
      }
    }
  }
}
```

#### Agregación de Promedio
```json
GET /musicians/_search
{
  "size": 0,
  "aggs": {
    "avg_rating": {
      "avg": {
        "field": "rating"
      }
    }
  }
}
```

### 7. Búsquedas Avanzadas

#### Búsqueda Multi-campo
```json
GET /musicians/_search
{
  "query": {
    "multi_match": {
      "query": "rock guitar",
      "fields": ["name", "genres", "instruments"],
      "type": "best_fields"
    }
  }
}
```

#### Búsqueda Fuzzy
```json
GET /musicians/_search
{
  "query": {
    "fuzzy": {
      "name": {
        "value": "santana",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

#### Búsqueda con Wildcards
```json
GET /musicians/_search
{
  "query": {
    "wildcard": {
      "name": "*ana*"
    }
  }
}
```

### 8. Optimización de Rendimiento

#### Índices Compuestos
```json
PUT /musicians
{
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "instruments": { "type": "keyword" },
      "location": { "type": "geo_point" },
      "rating": { "type": "float" },
      "genres": { "type": "keyword" }
    }
  },
  "settings": {
    "index": {
      "number_of_shards": 3,
      "number_of_replicas": 1,
      "refresh_interval": "1s"
    }
  }
}
```

#### Bulk Operations
```json
POST /_bulk
{"index": {"_index": "musicians"}}
{"name": "John Mayer", "instruments": ["guitar"], "rating": 4.7}
{"index": {"_index": "musicians"}}
{"name": "Norah Jones", "instruments": ["piano"], "rating": 4.6}
{"index": {"_index": "musicians"}}
{"name": "Ed Sheeran", "instruments": ["guitar", "vocals"], "rating": 4.8}
```

### 9. Integración con .NET

#### Instalación del Cliente
```bash
dotnet add package NEST
```

#### Configuración del Cliente
```csharp
using Nest;

var settings = new ConnectionSettings(new Uri("http://localhost:9200"))
    .DefaultIndex("musicians");

var client = new ElasticClient(settings);
```

#### Operaciones Básicas
```csharp
// Crear documento
var musician = new Musician
{
    Name = "Carlos Santana",
    Instruments = new[] { "guitar", "electric guitar" },
    Rating = 4.8,
    Genres = new[] { "rock", "latin", "blues" }
};

var response = await client.IndexDocumentAsync(musician);

// Búsqueda
var searchResponse = await client.SearchAsync<Musician>(s => s
    .Query(q => q
        .Match(m => m
            .Field(f => f.Instruments)
            .Query("guitar")
        )
    )
);
```

### 10. Monitoreo y Mantenimiento

#### Health Check
```bash
GET /_cluster/health
GET /_cat/indices?v
GET /_cat/nodes?v
```

#### Optimización de Índices
```bash
POST /musicians/_forcemerge
POST /musicians/_refresh
```

#### Limpieza de Índices Antiguos
```bash
DELETE /musicians-2023-*
```

## Ejercicios Prácticos

### Ejercicio 1: Configuración Inicial
Configura Elasticsearch en tu máquina local y crea un índice para músicos.

### Ejercicio 2: CRUD Básico
Implementa operaciones CRUD completas para gestionar perfiles de músicos.

### Ejercicio 3: Búsquedas Simples
Crea búsquedas básicas por nombre, instrumento y género.

### Ejercicio 4: Filtros Avanzados
Implementa filtros combinados usando consultas bool.

### Ejercicio 5: Búsquedas Geográficas
Crea búsquedas por proximidad geográfica.

### Ejercicio 6: Agregaciones Básicas
Implementa agregaciones para contar instrumentos y calcular promedios.

### Ejercicio 7: Búsquedas Multi-campo
Crea búsquedas que busquen en múltiples campos simultáneamente.

### Ejercicio 8: Optimización de Rendimiento
Optimiza un índice existente y mide la mejora en el rendimiento.

### Ejercicio 9: Integración con .NET
Crea una aplicación .NET que se conecte a Elasticsearch.

### Ejercicio 10: Sistema de Búsqueda Completo
Implementa un sistema de búsqueda completo para músicos con filtros avanzados.

## Proyecto del Módulo

### Sistema de Búsqueda de Músicos
Construye un sistema completo de búsqueda de músicos que incluya:
- Creación y gestión de perfiles
- Búsquedas avanzadas con filtros
- Agregaciones para análisis
- Interfaz de usuario para búsquedas
- API REST para integración

## Evaluación

### Criterios de Evaluación
- Configuración correcta de Elasticsearch
- Implementación de operaciones CRUD
- Creación de búsquedas complejas
- Uso efectivo de agregaciones
- Optimización de rendimiento
- Integración con aplicaciones .NET

### Preguntas de Evaluación
1. ¿Cuál es la diferencia entre un índice y un documento en Elasticsearch?
2. ¿Cómo optimizarías un índice para búsquedas frecuentes?
3. ¿Qué tipos de agregaciones son más útiles para análisis de datos?
4. ¿Cómo manejarías la escalabilidad en un cluster de Elasticsearch?

## Recursos Adicionales

### Documentación Oficial
- [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [NEST Client Documentation](https://www.elastic.co/guide/en/elasticsearch/client/net-api/current/index.html)

### Herramientas
- Kibana para visualización
- Elasticsearch Head para administración
- Postman para testing de APIs

### Próximos Pasos
En el siguiente módulo aprenderás sobre Neo4j y bases de datos de grafos para manejar relaciones complejas entre entidades.
