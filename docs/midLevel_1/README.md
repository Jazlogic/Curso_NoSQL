# 🔶 midLevel_1 - MongoDB Avanzado

## 📋 Descripción del Módulo

Este módulo te lleva al siguiente nivel con MongoDB, cubriendo temas avanzados como agregaciones complejas, índices optimizados, transacciones, replicación y sharding. Aprenderás técnicas profesionales para optimizar el rendimiento y escalabilidad de tus aplicaciones MongoDB.

## 🎯 Objetivos de Aprendizaje

- Dominar el framework de agregación de MongoDB
- Diseñar e implementar índices optimizados
- Implementar transacciones y operaciones atómicas
- Configurar replicación y alta disponibilidad
- Implementar sharding para escalabilidad horizontal
- Crear un sistema de analytics avanzado

## 📚 Contenido Teórico

### 1. Framework de Agregación Avanzado

#### 1.1 Pipeline de Agregación
El framework de agregación de MongoDB procesa documentos a través de un pipeline de etapas.

```javascript
// Estructura básica del pipeline
db.collection.aggregate([
  { $match: { ... } },      // Filtrar documentos
  { $group: { ... } },      // Agrupar documentos
  { $sort: { ... } },       // Ordenar resultados
  { $limit: n },            // Limitar resultados
  { $project: { ... } }     // Proyectar campos
])
```

#### 1.2 Etapas de Agregación Principales

##### $match - Filtrado
```javascript
// Filtrar usuarios activos mayores de 25 años
db.users.aggregate([
  {
    $match: {
      active: true,
      age: { $gt: 25 }
    }
  }
])

// Filtrar por múltiples condiciones
db.users.aggregate([
  {
    $match: {
      $or: [
        { role: "admin" },
        { role: "moderator" }
      ],
      lastLogin: { $gte: new Date("2024-01-01") }
    }
  }
])
```

##### $group - Agrupación
```javascript
// Agrupar usuarios por ciudad y contar
db.users.aggregate([
  {
    $group: {
      _id: "$city",
      totalUsers: { $sum: 1 },
      averageAge: { $avg: "$age" },
      maxAge: { $max: "$age" },
      minAge: { $min: "$age" }
    }
  }
])

// Agrupar por múltiples campos
db.users.aggregate([
  {
    $group: {
      _id: {
        city: "$city",
        role: "$role"
      },
      count: { $sum: 1 },
      users: { $push: "$name" }
    }
  }
])
```

##### $project - Proyección
```javascript
// Proyectar campos específicos
db.users.aggregate([
  {
    $project: {
      _id: 0,
      fullName: { $concat: ["$firstName", " ", "$lastName"] },
      age: 1,
      city: 1,
      isAdult: { $gte: ["$age", 18] }
    }
  }
])

// Proyectar con cálculos
db.users.aggregate([
  {
    $project: {
      name: 1,
      age: 1,
      birthYear: { $subtract: [2024, "$age"] },
      ageGroup: {
        $switch: {
          branches: [
            { case: { $lt: ["$age", 18] }, then: "Minor" },
            { case: { $lt: ["$age", 30] }, then: "Young Adult" },
            { case: { $lt: ["$age", 50] }, then: "Adult" }
          ],
          default: "Senior"
        }
      }
    }
  }
])
```

##### $lookup - Join entre Colecciones
```javascript
// Join entre usuarios y pedidos
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "userId",
      as: "orders"
    }
  },
  {
    $project: {
      name: 1,
      email: 1,
      totalOrders: { $size: "$orders" },
      totalSpent: { $sum: "$orders.total" }
    }
  }
])

// Join con pipeline
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      let: { userId: "$_id" },
      pipeline: [
        {
          $match: {
            $expr: { $eq: ["$userId", "$$userId"] }
          }
        },
        {
          $match: {
            status: "completed",
            createdAt: { $gte: new Date("2024-01-01") }
          }
        }
      ],
      as: "recentOrders"
    }
  }
])
```

#### 1.3 Operadores de Expresión Avanzados

##### Operadores Condicionales
```javascript
// $cond - Condición simple
db.users.aggregate([
  {
    $project: {
      name: 1,
      status: {
        $cond: {
          if: { $gte: ["$age", 18] },
          then: "Adult",
          else: "Minor"
        }
      }
    }
  }
])

// $switch - Múltiples condiciones
db.users.aggregate([
  {
    $project: {
      name: 1,
      tier: {
        $switch: {
          branches: [
            { case: { $gte: ["$points", 1000] }, then: "Gold" },
            { case: { $gte: ["$points", 500] }, then: "Silver" },
            { case: { $gte: ["$points", 100] }, then: "Bronze" }
          ],
          default: "Basic"
        }
      }
    }
  }
])
```

##### Operadores de Array
```javascript
// $filter - Filtrar arrays
db.users.aggregate([
  {
    $project: {
      name: 1,
      activeHobbies: {
        $filter: {
          input: "$hobbies",
          as: "hobby",
          cond: { $eq: ["$$hobby.status", "active"] }
        }
      }
    }
  }
])

// $map - Transformar arrays
db.users.aggregate([
  {
    $project: {
      name: 1,
      hobbyCounts: {
        $map: {
          input: "$hobbies",
          as: "hobby",
          in: {
            name: "$$hobby.name",
            count: "$$hobby.count"
          }
        }
      }
    }
  }
])
```

### 2. Índices Avanzados

#### 2.1 Tipos de Índices

##### Índices Compuestos
```javascript
// Índice compuesto para consultas de usuario
db.users.createIndex({
  "city": 1,
  "age": 1,
  "active": 1
})

// Índice compuesto con orden mixto
db.users.createIndex({
  "city": 1,
  "age": -1,
  "createdAt": -1
})
```

##### Índices de Texto
```javascript
// Índice de texto en múltiples campos
db.users.createIndex({
  "firstName": "text",
  "lastName": "text",
  "bio": "text"
})

// Búsqueda de texto
db.users.find({
  $text: {
    $search: "Juan Pérez",
    $language: "es"
  }
})
```

##### Índices Geoespaciales
```javascript
// Índice 2dsphere para coordenadas
db.locations.createIndex({
  "location": "2dsphere"
})

// Consulta geoespacial
db.locations.find({
  location: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [-73.97, 40.77]
      },
      $maxDistance: 1000
    }
  }
})
```

##### Índices de Hashed
```javascript
// Índice hashed para sharding
db.users.createIndex({
  "email": "hashed"
})
```

#### 2.2 Optimización de Índices

##### Análisis de Consultas
```javascript
// Analizar consulta con explain
db.users.find({
  city: "Madrid",
  age: { $gt: 25 }
}).explain("executionStats")

// Analizar agregación
db.users.aggregate([
  { $match: { city: "Madrid" } },
  { $group: { _id: "$age", count: { $sum: 1 } } }
]).explain("executionStats")
```

##### Índices Cubiertos
```javascript
// Crear índice que cubra la consulta
db.users.createIndex({
  "city": 1,
  "age": 1,
  "name": 1
})

// Consulta que usa solo el índice
db.users.find(
  { city: "Madrid", age: { $gt: 25 } },
  { name: 1, _id: 0 }
)
```

### 3. Transacciones

#### 3.1 Transacciones Básicas
```javascript
// Transacción simple
const session = db.getMongo().startSession();

session.startTransaction();

try {
  // Operaciones dentro de la transacción
  db.users.updateOne(
    { _id: userId },
    { $inc: { balance: -100 } },
    { session }
  );
  
  db.payments.insertOne({
    userId: userId,
    amount: 100,
    date: new Date()
  }, { session });
  
  // Commit de la transacción
  await session.commitTransaction();
} catch (error) {
  // Rollback en caso de error
  await session.abortTransaction();
} finally {
  session.endSession();
}
```

#### 3.2 Transacciones con Retry
```javascript
// Función con retry automático
async function executeWithRetry(operation) {
  let retries = 3;
  
  while (retries > 0) {
    try {
      const session = db.getMongo().startSession();
      session.startTransaction();
      
      const result = await operation(session);
      
      await session.commitTransaction();
      session.endSession();
      
      return result;
    } catch (error) {
      if (error.hasErrorLabel('TransientTransactionError') && retries > 0) {
        retries--;
        await new Promise(resolve => setTimeout(resolve, 1000));
        continue;
      }
      throw error;
    }
  }
}
```

### 4. Replicación

#### 4.1 Configuración de Replica Set
```javascript
// Configuración de replica set
config = {
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
}

rs.initiate(config);
```

#### 4.2 Lectura desde Secundarios
```javascript
// Configurar preferencias de lectura
db.users.find().readPref('secondary');

// Configurar preferencias por operación
db.users.find().readPref('secondaryPreferred');

// Verificar estado del replica set
rs.status();
```

### 5. Sharding

#### 5.1 Configuración de Sharding
```javascript
// Habilitar sharding para base de datos
sh.enableSharding("mydb");

// Habilitar sharding para colección
sh.shardCollection("mydb.users", { "city": 1 });

// Agregar shards
sh.addShard("shard1/localhost:27018");
sh.addShard("shard2/localhost:27019");
```

#### 5.2 Estrategias de Sharding

##### Sharding por Rango
```javascript
// Sharding por rango de fechas
sh.shardCollection("mydb.events", { "date": 1 });

// Crear chunks por rango
sh.splitAt("mydb.events", { "date": new Date("2024-06-01") });
sh.splitAt("mydb.events", { "date": new Date("2024-12-01") });
```

##### Sharding por Hash
```javascript
// Sharding por hash del email
sh.shardCollection("mydb.users", { "email": "hashed" });
```

### 6. Monitoreo y Performance

#### 6.1 Métricas de Performance
```javascript
// Estadísticas de la base de datos
db.stats();

// Estadísticas de colección
db.users.stats();

// Estadísticas de índices
db.users.getIndexes();
```

#### 6.2 Profiling
```javascript
// Habilitar profiling
db.setProfilingLevel(2);

// Ver queries lentos
db.system.profile.find({
  millis: { $gt: 100 }
}).sort({ ts: -1 });
```

## 🛠️ Ejercicios Prácticos

### Ejercicio 1: Pipeline de Agregación Complejo
**Objetivo**: Crear pipeline de agregación para análisis de ventas

**Pasos**:
1. Crear colección de ventas con productos y usuarios
2. Implementar pipeline para análisis mensual
3. Calcular métricas por categoría de producto
4. Crear ranking de vendedores
5. Generar reporte de tendencias

**Resultado esperado**: Pipeline de agregación funcional y optimizado

---

### Ejercicio 2: Sistema de Índices Optimizado
**Objetivo**: Diseñar e implementar índices para aplicación de e-commerce

**Pasos**:
1. Analizar patrones de consulta de la aplicación
2. Diseñar índices compuestos optimizados
3. Implementar índices de texto para búsqueda
4. Crear índices geoespaciales para ubicaciones
5. Optimizar consultas con índices cubiertos

**Resultado esperado**: Sistema de índices que mejore significativamente el rendimiento

---

### Ejercicio 3: Transacciones Complejas
**Objetivo**: Implementar sistema de transferencias bancarias

**Pasos**:
1. Diseñar esquema para cuentas bancarias
2. Implementar transferencias con transacciones
3. Manejar casos de error y rollback
4. Implementar retry logic para errores transitorios
5. Crear tests para validar consistencia

**Resultado esperado**: Sistema de transferencias robusto y consistente

---

### Ejercicio 4: Replica Set Configurado
**Objetivo**: Configurar replica set de 3 nodos

**Pasos**:
1. Configurar 3 instancias de MongoDB
2. Inicializar replica set
3. Configurar preferencias de lectura
4. Probar failover automático
5. Monitorear estado del replica set

**Resultado esperado**: Replica set funcional con alta disponibilidad

---

### Ejercicio 5: Sharding Implementado
**Objetivo**: Implementar sharding para colección de eventos

**Pasos**:
1. Configurar cluster de sharding
2. Implementar sharding por rango de fechas
3. Distribuir datos entre shards
4. Monitorear distribución de chunks
5. Optimizar consultas en cluster

**Resultado esperado**: Cluster de sharding funcional y escalable

---

### Ejercicio 6: Sistema de Analytics Avanzado
**Objetivo**: Crear dashboard de analytics en tiempo real

**Pasos**:
1. Diseñar esquema para métricas de usuario
2. Implementar agregaciones en tiempo real
3. Crear índices optimizados para analytics
4. Implementar caché para consultas frecuentes
5. Crear API para dashboard

**Resultado esperado**: Sistema de analytics completo y performante

---

### Ejercicio 7: Optimización de Consultas
**Objetivo**: Optimizar consultas complejas de aplicación

**Pasos**:
1. Identificar consultas lentas con profiling
2. Analizar planes de ejecución
3. Rediseñar esquemas y consultas
4. Implementar índices optimizados
5. Medir mejoras de rendimiento

**Resultado esperado**: Consultas optimizadas con mejor rendimiento

---

### Ejercicio 8: Sistema de Búsqueda Avanzada
**Objetivo**: Implementar motor de búsqueda con MongoDB

**Pasos**:
1. Diseñar esquema para documentos de búsqueda
2. Implementar índices de texto optimizados
3. Crear pipeline de búsqueda con agregaciones
4. Implementar filtros y facetas
5. Crear API de búsqueda

**Resultado esperado**: Motor de búsqueda funcional y eficiente

---

### Ejercicio 9: Monitoreo y Alertas
**Objetivo**: Implementar sistema de monitoreo para MongoDB

**Pasos**:
1. Configurar métricas de performance
2. Implementar alertas para métricas críticas
3. Crear dashboard de monitoreo
4. Configurar logging estructurado
5. Implementar health checks

**Resultado esperado**: Sistema de monitoreo completo

---

### Ejercicio 10: Proyecto Integrador
**Objetivo**: Crear sistema de analytics para plataforma de música

**Pasos**:
1. Diseñar esquema para métricas musicales
2. Implementar agregaciones complejas
3. Crear índices optimizados
4. Implementar transacciones para operaciones críticas
5. Crear API completa con documentación

**Resultado esperado**: Sistema de analytics musical completo

## 🎯 Proyecto del Módulo: Sistema de Analytics con MongoDB

### Descripción
Crear un sistema completo de analytics que demuestre todos los conocimientos avanzados de MongoDB adquiridos en este módulo.

### Funcionalidades Requeridas
- ✅ Pipeline de agregación complejo para métricas
- ✅ Sistema de índices optimizados
- ✅ Transacciones para operaciones críticas
- ✅ Replica set configurado
- ✅ Sharding implementado
- ✅ Dashboard de analytics en tiempo real
- ✅ API REST completa

### Arquitectura del Sistema
```javascript
// Estructura de colecciones
analytics.events          // Eventos de usuario
analytics.metrics         // Métricas agregadas
analytics.users           // Perfiles de usuario
analytics.products        // Productos analizados
analytics.reports         // Reportes generados

// Índices optimizados
{ "userId": 1, "eventType": 1, "timestamp": -1 }
{ "category": 1, "date": 1, "value": -1 }
{ "location": "2dsphere" }
{ "searchText": "text" }
```

### Tecnologías Utilizadas
- MongoDB 6.0+
- MongoDB Compass
- Node.js/Python para API
- React/Vue para dashboard
- Redis para caché
- Docker para despliegue

### Entregables
1. Sistema de analytics funcional
2. Documentación técnica completa
3. Scripts de configuración MongoDB
4. Tests de performance
5. Manual de usuario y administración

## 📝 Quiz de Autoevaluación

### Pregunta 1
¿Qué etapa del pipeline de agregación se usa para filtrar documentos?
- [ ] `$filter`
- [ ] `$match`
- [ ] `$where`
- [ ] `$find`

### Pregunta 2
¿Cuál es el tipo de índice más apropiado para consultas geoespaciales?
- [ ] `2d`
- [ ] `2dsphere`
- [ ] `geo`
- [ ] `spatial`

### Pregunta 3
¿Qué comando se usa para analizar el rendimiento de una consulta?
- [ ] `analyze()`
- [ ] `explain()`
- [ ] `profile()`
- [ ] `stats()`

### Pregunta 4
¿Cuál es el número mínimo de nodos para un replica set?
- [ ] 1
- [ ] 2
- [ ] 3
- [ ] 4

### Pregunta 5
¿Qué estrategia de sharding es mejor para datos con distribución uniforme?
- [ ] Sharding por rango
- [ ] Sharding por hash
- [ ] Sharding por zona
- [ ] Sharding manual

## 🔗 Enlaces y Recursos

### 📖 Documentación Oficial
- [MongoDB Aggregation](https://docs.mongodb.com/manual/aggregation/)
- [MongoDB Indexes](https://docs.mongodb.com/manual/indexes/)
- [MongoDB Transactions](https://docs.mongodb.com/manual/core/transactions/)
- [MongoDB Replication](https://docs.mongodb.com/manual/replication/)
- [MongoDB Sharding](https://docs.mongodb.com/manual/sharding/)

### 🎥 Tutoriales y Cursos
- [MongoDB University - Advanced Aggregation](https://university.mongodb.com/)
- [MongoDB Performance Best Practices](https://docs.mongodb.com/manual/core/performance/)

### 🛠️ Herramientas
- [MongoDB Compass](https://www.mongodb.com/products/compass)
- [MongoDB Charts](https://www.mongodb.com/products/charts)
- [MongoDB Ops Manager](https://www.mongodb.com/products/ops-manager)

---

## 🚀 Próximo Módulo

**Siguiente**: [midLevel_2 - Elasticsearch y Búsqueda](../midLevel_2/README.md)

**Tema**: Elasticsearch, búsqueda full-text, análisis, agregaciones y Kibana

---

**¡Has completado el módulo intermedio! Ahora dominas MongoDB avanzado y estás listo para Elasticsearch.** 🎉
