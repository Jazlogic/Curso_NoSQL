# Módulo Senior 2: Arquitecturas Híbridas NoSQL y Persistencia Políglota

## Descripción del Módulo
En este módulo avanzado aprenderás a diseñar e implementar arquitecturas híbridas que combinen múltiples tipos de bases de datos NoSQL para optimizar diferentes aspectos de una aplicación. Aprenderás sobre persistencia políglota y cómo elegir la base de datos correcta para cada caso de uso específico.

## Objetivos de Aprendizaje
- Comprender los principios de persistencia políglota
- Diseñar arquitecturas híbridas NoSQL
- Implementar sincronización entre diferentes bases de datos
- Aplicar patrones de diseño para sistemas distribuidos
- Optimizar el rendimiento usando múltiples tipos de almacenamiento

## Contenido del Módulo

### 1. Fundamentos de Persistencia Políglota

#### ¿Qué es la Persistencia Políglota?
La persistencia políglota es un enfoque arquitectónico que utiliza múltiples tipos de bases de datos, cada una optimizada para un caso de uso específico. En lugar de usar una sola base de datos para todo, se selecciona la herramienta más apropiada para cada tarea.

#### Ventajas de la Persistencia Políglota
- **Optimización Específica**: Cada base de datos está optimizada para su caso de uso
- **Mejor Rendimiento**: Aprovecha las fortalezas de cada tecnología
- **Escalabilidad Selectiva**: Escala solo los componentes que lo necesitan
- **Flexibilidad**: Permite evolucionar diferentes partes del sistema independientemente
- **Resistencia**: Reduce el riesgo de fallo total del sistema

#### Desventajas y Consideraciones
- **Complejidad**: Mayor complejidad en el diseño y mantenimiento
- **Consistencia**: Desafíos para mantener consistencia entre sistemas
- **Operaciones**: Mayor complejidad en operaciones y monitoreo
- **Costo**: Múltiples licencias y infraestructuras

### 2. Selección de Bases de Datos por Caso de Uso

#### Análisis de Requisitos
Antes de diseñar una arquitectura híbrida, es crucial analizar los requisitos de la aplicación:

```yaml
# Requisitos de la Plataforma Musical
Data_Requirements:
  User_Profiles:
    - Read-heavy
    - Complex queries
    - ACID transactions
    - Recommendation: MongoDB
  
  Real_Time_Chat:
    - Write-heavy
    - Low latency
    - Pub/Sub patterns
    - Recommendation: Redis
  
  Search_Engine:
    - Full-text search
    - Complex aggregations
    - Analytics
    - Recommendation: Elasticsearch
  
  Social_Relationships:
    - Graph queries
    - Relationship traversal
    - Network analysis
    - Recommendation: Neo4j
  
  Analytics_Data:
    - Time-series data
    - High write throughput
    - Batch processing
    - Recommendation: Cassandra
```

#### Matriz de Decisión
```markdown
| Caso de Uso          | MongoDB | Redis | Elasticsearch | Neo4j | Cassandra |
|----------------------|---------|-------|---------------|-------|-----------|
| Perfiles de Usuario  |    ✓    |   ✗   |       ✗       |   ✗   |     ✗     |
| Chat en Tiempo Real |    ✗    |   ✓    |       ✗       |   ✗   |     ✗     |
| Búsqueda Avanzada   |    ✗    |   ✗    |       ✓       |   ✗   |     ✗     |
| Relaciones Sociales |    ✗    |   ✗    |       ✗       |   ✓   |     ✗     |
| Métricas y Analytics|    ✗    |   ✗    |       ✗       |   ✗   |     ✓     |
```

### 3. Arquitectura Híbrida para Plataforma Musical

#### Diagrama de Arquitectura
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend     │    │   API Gateway   │    │   Load Balancer │
│   (React/Vue)  │◄──►│   (Kong/Nginx)  │◄──►│   (HAProxy)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Microservices Layer                         │
├─────────────────┬─────────────────┬─────────────────┬─────────┤
│  User Service   │  Chat Service   │ Search Service  │Analytics│
│   (MongoDB)     │   (Redis)       │(Elasticsearch)  │Service  │
└─────────────────┴─────────────────┴─────────────────┴─────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Data Layer                                  │
├─────────────────┬─────────────────┬─────────────────┬─────────┤
│    MongoDB      │     Redis       │ Elasticsearch   │Cassandra│
│  (User Data)    │  (Cache/Chat)   │  (Search)       │(Metrics)│
└─────────────────┴─────────────────┴─────────────────┴─────────┘
```

#### Servicios y sus Bases de Datos
```csharp
// User Service - MongoDB
public class UserService
{
    private readonly IMongoCollection<User> _users;
    
    public async Task<User> CreateUserAsync(User user)
    {
        await _users.InsertOneAsync(user);
        
        // Sincronizar con Elasticsearch para búsquedas
        await _searchService.IndexUserAsync(user);
        
        // Sincronizar con Redis para caché
        await _cacheService.CacheUserAsync(user);
        
        return user;
    }
}

// Chat Service - Redis
public class ChatService
{
    private readonly IDatabase _redis;
    
    public async Task SendMessageAsync(ChatMessage message)
    {
        // Almacenar en Redis para tiempo real
        await _redis.ListLeftPushAsync($"chat:{message.ChatId}", 
            JsonSerializer.Serialize(message));
        
        // Persistir en MongoDB para historial
        await _messageRepository.SaveAsync(message);
    }
}

// Search Service - Elasticsearch
public class SearchService
{
    private readonly ElasticClient _elasticsearch;
    
    public async Task<SearchResult> SearchMusiciansAsync(SearchQuery query)
    {
        var response = await _elasticsearch.SearchAsync<Musician>(s => s
            .Query(q => q
                .MultiMatch(m => m
                    .Query(query.Term)
                    .Fields(f => f.Field(m => m.Name).Field(m => m.Instruments))
                )
            )
        );
        
        return MapToSearchResult(response);
    }
}
```

### 4. Patrones de Sincronización

#### Sincronización Síncrona
```csharp
public class UserService
{
    public async Task<User> CreateUserAsync(User user)
    {
        try
        {
            // 1. Crear en MongoDB (fuente de verdad)
            var createdUser = await _mongoRepository.CreateAsync(user);
            
            // 2. Sincronizar con Elasticsearch
            await _elasticsearchService.IndexUserAsync(createdUser);
            
            // 3. Sincronizar con Redis
            await _redisService.CacheUserAsync(createdUser);
            
            // 4. Crear nodo en Neo4j para relaciones sociales
            await _graphService.CreateUserNodeAsync(createdUser);
            
            return createdUser;
        }
        catch (Exception ex)
        {
            // Rollback o compensación
            await RollbackUserCreationAsync(user);
            throw;
        }
    }
}
```

#### Sincronización Asíncrona con Eventos
```csharp
public class UserCreatedEvent
{
    public Guid UserId { get; set; }
    public string Username { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class UserService
{
    public async Task<User> CreateUserAsync(User user)
    {
        // Solo crear en MongoDB
        var createdUser = await _mongoRepository.CreateAsync(user);
        
        // Publicar evento para sincronización asíncrona
        await _eventBus.PublishAsync(new UserCreatedEvent
        {
            UserId = createdUser.Id,
            Username = createdUser.Username,
            CreatedAt = createdUser.CreatedAt
        });
        
        return createdUser;
    }
}

// Event Handlers para sincronización
public class UserCreatedEventHandler : IEventHandler<UserCreatedEvent>
{
    public async Task HandleAsync(UserCreatedEvent @event)
    {
        // Sincronizar con Elasticsearch
        await _elasticsearchService.IndexUserAsync(@event.UserId);
        
        // Sincronizar con Redis
        await _redisService.CacheUserAsync(@event.UserId);
        
        // Crear nodo en Neo4j
        await _graphService.CreateUserNodeAsync(@event.UserId);
    }
}
```

#### Sincronización con Colas de Mensajes
```csharp
public class SyncMessage
{
    public string Operation { get; set; } // CREATE, UPDATE, DELETE
    public string EntityType { get; set; } // USER, MUSICIAN, etc.
    public Guid EntityId { get; set; }
    public object Data { get; set; }
}

public class SyncService
{
    public async Task SyncToAllDatabasesAsync(SyncMessage message)
    {
        var tasks = new List<Task>();
        
        switch (message.EntityType)
        {
            case "USER":
                tasks.Add(SyncUserToElasticsearchAsync(message));
                tasks.Add(SyncUserToRedisAsync(message));
                tasks.Add(SyncUserToNeo4jAsync(message));
                break;
                
            case "MUSICIAN":
                tasks.Add(SyncMusicianToElasticsearchAsync(message));
                tasks.Add(SyncMusicianToRedisAsync(message));
                break;
        }
        
        await Task.WhenAll(tasks);
    }
}
```

### 5. Estrategias de Consistencia

#### Consistencia Eventual
```csharp
public class ConsistencyManager
{
    public async Task EnsureEventualConsistencyAsync()
    {
        // Verificar inconsistencias periódicamente
        var inconsistencies = await DetectInconsistenciesAsync();
        
        foreach (var inconsistency in inconsistencies)
        {
            await ResolveInconsistencyAsync(inconsistency);
        }
    }
    
    private async Task<List<Inconsistency>> DetectInconsistenciesAsync()
    {
        var inconsistencies = new List<Inconsistency>();
        
        // Comparar MongoDB vs Elasticsearch
        var mongoUsers = await _mongoRepository.GetAllAsync();
        var elasticUsers = await _elasticsearchService.GetAllAsync();
        
        var missingInElastic = mongoUsers.Where(u => 
            !elasticUsers.Any(e => e.Id == u.Id));
            
        foreach (var user in missingInElastic)
        {
            inconsistencies.Add(new Inconsistency
            {
                EntityId = user.Id,
                SourceDatabase = "MongoDB",
                TargetDatabase = "Elasticsearch",
                Operation = "CREATE"
            });
        }
        
        return inconsistencies;
    }
}
```

#### Patrón Saga para Transacciones Distribuidas
```csharp
public class UserCreationSaga
{
    public async Task<Result> ExecuteAsync(User user)
    {
        var sagaId = Guid.NewGuid();
        var saga = new Saga(sagaId, "UserCreation");
        
        try
        {
            // Paso 1: Crear en MongoDB
            var mongoUser = await _mongoRepository.CreateAsync(user);
            saga.AddStep("MongoDB", "COMPLETED", mongoUser);
            
            // Paso 2: Indexar en Elasticsearch
            await _elasticsearchService.IndexUserAsync(mongoUser);
            saga.AddStep("Elasticsearch", "COMPLETED", mongoUser);
            
            // Paso 3: Cachear en Redis
            await _redisService.CacheUserAsync(mongoUser);
            saga.AddStep("Redis", "COMPLETED", mongoUser);
            
            // Paso 4: Crear nodo en Neo4j
            await _graphService.CreateUserNodeAsync(mongoUser);
            saga.AddStep("Neo4j", "COMPLETED", mongoUser);
            
            saga.Status = "COMPLETED";
            await _sagaRepository.SaveAsync(saga);
            
            return Result.Success(mongoUser);
        }
        catch (Exception ex)
        {
            // Compensación
            await CompensateAsync(saga);
            return Result.Failure(ex.Message);
        }
    }
    
    private async Task CompensateAsync(Saga saga)
    {
        foreach (var step in saga.Steps.Where(s => s.Status == "COMPLETED"))
        {
            await CompensateStepAsync(step);
        }
    }
}
```

### 6. Optimización de Rendimiento

#### Caché Distribuido con Redis
```csharp
public class CacheService
{
    private readonly IDatabase _redis;
    private readonly IDistributedCache _distributedCache;
    
    public async Task<T> GetOrSetAsync<T>(string key, Func<Task<T>> factory, 
        TimeSpan? expiration = null)
    {
        // Intentar obtener del caché local
        var cached = await _distributedCache.GetAsync(key);
        if (cached != null)
        {
            return JsonSerializer.Deserialize<T>(cached);
        }
        
        // Intentar obtener del caché distribuido
        var redisValue = await _redis.StringGetAsync(key);
        if (!redisValue.IsNull)
        {
            var value = JsonSerializer.Deserialize<T>(redisValue);
            await _distributedCache.SetAsync(key, redisValue, 
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(30)
                });
            return value;
        }
        
        // Obtener de la fuente de datos
        var data = await factory();
        
        // Almacenar en ambos cachés
        var serialized = JsonSerializer.Serialize(data);
        await _redis.StringSetAsync(key, serialized, expiration);
        await _distributedCache.SetAsync(key, serialized, 
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(30)
            });
        
        return data;
    }
}
```

#### Búsqueda Híbrida
```csharp
public class HybridSearchService
{
    public async Task<SearchResult> SearchAsync(SearchQuery query)
    {
        var tasks = new List<Task<SearchResult>>();
        
        // Búsqueda en Elasticsearch (principal)
        tasks.Add(_elasticsearchService.SearchAsync(query));
        
        // Búsqueda en MongoDB (fallback)
        tasks.Add(_mongoService.SearchAsync(query));
        
        // Búsqueda en Redis (caché de resultados populares)
        tasks.Add(_redisService.SearchAsync(query));
        
        var results = await Task.WhenAll(tasks);
        
        // Combinar y rankear resultados
        return CombineAndRankResults(results);
    }
    
    private SearchResult CombineAndRankResults(SearchResult[] results)
    {
        var combined = new SearchResult();
        var allItems = new List<SearchItem>();
        
        foreach (var result in results)
        {
            allItems.AddRange(result.Items);
        }
        
        // Eliminar duplicados y rankear
        var uniqueItems = allItems
            .GroupBy(i => i.Id)
            .Select(g => g.OrderByDescending(i => i.Score).First())
            .OrderByDescending(i => i.Score)
            .ToList();
        
        combined.Items = uniqueItems;
        combined.TotalCount = uniqueItems.Count;
        
        return combined;
    }
}
```

### 7. Monitoreo y Observabilidad

#### Métricas de Rendimiento
```csharp
public class PerformanceMonitor
{
    private readonly IMetrics _metrics;
    
    public async Task MonitorDatabasePerformanceAsync()
    {
        // MongoDB
        var mongoLatency = await MeasureMongoLatencyAsync();
        _metrics.Record("mongodb.latency", mongoLatency);
        
        // Redis
        var redisLatency = await MeasureRedisLatencyAsync();
        _metrics.Record("redis.latency", redisLatency);
        
        // Elasticsearch
        var elasticLatency = await MeasureElasticsearchLatencyAsync();
        _metrics.Record("elasticsearch.latency", elasticLatency);
        
        // Neo4j
        var neo4jLatency = await MeasureNeo4jLatencyAsync();
        _metrics.Record("neo4j.latency", neo4jLatency);
    }
    
    public async Task MonitorSyncStatusAsync()
    {
        var syncStatus = await GetSyncStatusAsync();
        
        foreach (var status in syncStatus)
        {
            _metrics.Record($"sync.{status.Source}.{status.Target}.lag", 
                status.LagInSeconds);
        }
    }
}
```

#### Health Checks
```csharp
public class DatabaseHealthCheck : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, CancellationToken cancellationToken = default)
    {
        var healthChecks = new List<Task<bool>>
        {
            CheckMongoHealthAsync(),
            CheckRedisHealthAsync(),
            CheckElasticsearchHealthAsync(),
            CheckNeo4jHealthAsync()
        };
        
        var results = await Task.WhenAll(healthChecks);
        var allHealthy = results.All(r => r);
        
        if (allHealthy)
        {
            return HealthCheckResult.Healthy("All databases are healthy");
        }
        
        var unhealthyCount = results.Count(r => !r);
        return HealthCheckResult.Unhealthy(
            $"{unhealthyCount} databases are unhealthy");
    }
}
```

### 8. Implementación Práctica

#### Configuración de Dependencias
```csharp
// Program.cs
builder.Services.AddMongoDB(builder.Configuration.GetSection("MongoDB"));
builder.Services.AddRedis(builder.Configuration.GetSection("Redis"));
builder.Services.AddElasticsearch(builder.Configuration.GetSection("Elasticsearch"));
builder.Services.AddNeo4j(builder.Configuration.GetSection("Neo4j"));
builder.Services.AddCassandra(builder.Configuration.GetSection("Cassandra"));

// Configurar sincronización
builder.Services.AddScoped<ISyncService, SyncService>();
builder.Services.AddScoped<IConsistencyManager, ConsistencyManager>();
builder.Services.AddScoped<IPerformanceMonitor, PerformanceMonitor>();

// Configurar eventos
builder.Services.AddEventBus(builder.Configuration.GetSection("EventBus"));
```

#### Configuración de Base de Datos
```json
{
  "MongoDB": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "mussikon"
  },
  "Redis": {
    "ConnectionString": "localhost:6379",
    "InstanceName": "mussikon"
  },
  "Elasticsearch": {
    "Url": "http://localhost:9200",
    "DefaultIndex": "mussikon"
  },
  "Neo4j": {
    "Uri": "neo4j://localhost:7687",
    "Username": "neo4j",
    "Password": "password"
  },
  "Cassandra": {
    "ContactPoints": ["localhost"],
    "Keyspace": "mussikon"
  }
}
```

### 9. Casos de Uso Específicos

#### Sistema de Recomendaciones Híbrido
```csharp
public class HybridRecommendationService
{
    public async Task<List<Recommendation>> GetRecommendationsAsync(Guid userId)
    {
        var recommendations = new List<Recommendation>();
        
        // 1. Recomendaciones basadas en colaboraciones (Neo4j)
        var collaborationRecs = await _graphService
            .GetCollaborationRecommendationsAsync(userId);
        recommendations.AddRange(collaborationRecs);
        
        // 2. Recomendaciones basadas en preferencias (MongoDB)
        var preferenceRecs = await _mongoService
            .GetPreferenceRecommendationsAsync(userId);
        recommendations.AddRange(preferenceRecs);
        
        // 3. Recomendaciones basadas en búsquedas (Elasticsearch)
        var searchRecs = await _elasticsearchService
            .GetSearchBasedRecommendationsAsync(userId);
        recommendations.AddRange(searchRecs);
        
        // 4. Recomendaciones en caché (Redis)
        var cachedRecs = await _redisService
            .GetCachedRecommendationsAsync(userId);
        recommendations.AddRange(cachedRecs);
        
        // Combinar y rankear
        return RankRecommendations(recommendations);
    }
}
```

#### Sistema de Chat en Tiempo Real
```csharp
public class HybridChatService
{
    public async Task SendMessageAsync(ChatMessage message)
    {
        // 1. Almacenar en Redis para entrega inmediata
        await _redisService.StoreMessageAsync(message);
        
        // 2. Persistir en MongoDB para historial
        await _mongoService.StoreMessageAsync(message);
        
        // 3. Indexar en Elasticsearch para búsquedas
        await _elasticsearchService.IndexMessageAsync(message);
        
        // 4. Actualizar métricas en Cassandra
        await _cassandraService.UpdateChatMetricsAsync(message);
        
        // 5. Notificar a usuarios conectados
        await _signalRService.NotifyUsersAsync(message);
    }
    
    public async Task<List<ChatMessage>> GetChatHistoryAsync(Guid chatId, 
        DateTime? since = null)
    {
        if (since.HasValue && since.Value > DateTime.UtcNow.AddHours(-1))
        {
            // Mensajes recientes desde Redis
            return await _redisService.GetRecentMessagesAsync(chatId, since.Value);
        }
        
        // Mensajes históricos desde MongoDB
        return await _mongoService.GetChatHistoryAsync(chatId, since);
    }
}
```

### 10. Testing y Validación

#### Tests de Integración
```csharp
[TestFixture]
public class HybridArchitectureTests
{
    [Test]
    public async Task UserCreation_ShouldSyncToAllDatabases()
    {
        // Arrange
        var user = new User { Username = "testuser", Email = "test@test.com" };
        
        // Act
        var createdUser = await _userService.CreateUserAsync(user);
        
        // Assert
        var mongoUser = await _mongoService.GetByIdAsync(createdUser.Id);
        var elasticUser = await _elasticsearchService.GetByIdAsync(createdUser.Id);
        var redisUser = await _redisService.GetByIdAsync(createdUser.Id);
        var neo4jUser = await _neo4jService.GetByIdAsync(createdUser.Id);
        
        Assert.That(mongoUser, Is.Not.Null);
        Assert.That(elasticUser, Is.Not.Null);
        Assert.That(redisUser, Is.Not.Null);
        Assert.That(neo4jUser, Is.Not.Null);
    }
    
    [Test]
    public async Task DatabaseFailure_ShouldNotAffectOtherDatabases()
    {
        // Arrange
        _elasticsearchService.SimulateFailure();
        
        // Act & Assert
        Assert.DoesNotThrowAsync(async () =>
        {
            var user = new User { Username = "testuser", Email = "test@test.com" };
            await _userService.CreateUserAsync(user);
        });
    }
}
```

## Ejercicios Prácticos

### Ejercicio 1: Análisis de Requisitos
Analiza los requisitos de una plataforma musical y determina qué bases de datos usar para cada caso de uso.

### Ejercicio 2: Diseño de Arquitectura
Diseña una arquitectura híbrida completa para la plataforma musical.

### Ejercicio 3: Implementación de Sincronización
Implementa un sistema de sincronización entre MongoDB y Elasticsearch.

### Ejercicio 4: Patrón Saga
Implementa un patrón Saga para la creación de usuarios en múltiples bases de datos.

### Ejercicio 5: Sistema de Caché
Implementa un sistema de caché distribuido usando Redis y caché local.

### Ejercicio 6: Búsqueda Híbrida
Implementa un sistema de búsqueda que combine resultados de múltiples bases de datos.

### Ejercicio 7: Monitoreo de Rendimiento
Implementa un sistema de monitoreo para todas las bases de datos.

### Ejercicio 8: Health Checks
Implementa health checks para todas las bases de datos del sistema.

### Ejercicio 9: Sistema de Recomendaciones
Implementa un sistema de recomendaciones que use múltiples bases de datos.

### Ejercicio 10: Sistema Completo
Construye un sistema completo que integre todas las bases de datos.

## Proyecto del Módulo

### Plataforma Musical Híbrida
Construye una plataforma musical completa que use:
- MongoDB para perfiles de usuario
- Redis para chat y caché
- Elasticsearch para búsquedas
- Neo4j para relaciones sociales
- Cassandra para métricas y analytics

## Evaluación

### Criterios de Evaluación
- Diseño correcto de arquitectura híbrida
- Implementación de sincronización entre bases de datos
- Manejo de consistencia eventual
- Optimización de rendimiento
- Monitoreo y observabilidad
- Testing de integración

### Preguntas de Evaluación
1. ¿Cuándo es apropiado usar persistencia políglota?
2. ¿Cómo manejarías la consistencia entre múltiples bases de datos?
3. ¿Qué estrategias usarías para optimizar el rendimiento?
4. ¿Cómo monitorearías un sistema con múltiples bases de datos?

## Recursos Adicionales

### Documentación Oficial
- [MongoDB Best Practices](https://docs.mongodb.com/manual/core/best-practices/)
- [Redis Patterns](https://redis.io/topics/patterns)
- [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Neo4j Best Practices](https://neo4j.com/developer/guide-data-modeling/)

### Herramientas
- Docker Compose para desarrollo local
- Prometheus y Grafana para monitoreo
- Jaeger para tracing distribuido

### Próximos Pasos
En el siguiente módulo aprenderás sobre optimización de rendimiento y escalabilidad en sistemas NoSQL distribuidos.
