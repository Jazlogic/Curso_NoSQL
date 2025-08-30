# 🔰 junior_2 - MongoDB Básico

## 📋 Descripción del Módulo

Este módulo te introduce a MongoDB, la base de datos de documentos más popular del mundo. Aprenderás los conceptos fundamentales, instalación, operaciones CRUD básicas, y cómo trabajar con documentos y colecciones en MongoDB.

## 🎯 Objetivos de Aprendizaje

- Comprender qué es MongoDB y sus características principales
- Instalar y configurar MongoDB en tu sistema
- Aprender el modelo de datos de documentos
- Implementar operaciones CRUD básicas
- Trabajar con el shell de MongoDB
- Crear un sistema de gestión de biblioteca

## 📚 Contenido Teórico

### 1. ¿Qué es MongoDB?

MongoDB es una base de datos de documentos NoSQL que almacena datos en formato BSON (Binary JSON). Es una base de datos orientada a documentos que permite almacenar datos estructurados de manera flexible.

#### Características Principales:
- **Orientado a documentos**: Almacena datos en formato JSON/BSON
- **Esquema flexible**: No requiere estructura fija de datos
- **Alto rendimiento**: Optimizado para operaciones de lectura/escritura
- **Escalabilidad horizontal**: Fácil distribución en múltiples servidores
- **Soporte para agregaciones**: Framework de agregación potente

### 2. Instalación y Configuración

#### 2.1 Instalación en Windows
1. Descargar MongoDB Community Server desde [mongodb.com](https://www.mongodb.com/try/download/community)
2. Ejecutar el instalador y seguir las instrucciones
3. Crear directorio de datos: `C:\data\db`
4. Iniciar el servicio MongoDB

#### 2.2 Instalación en macOS
```bash
# Usando Homebrew
brew tap mongodb/brew
brew install mongodb-community

# Iniciar servicio
brew services start mongodb/brew/mongodb-community
```

#### 2.3 Instalación en Linux (Ubuntu)
```bash
# Importar clave pública
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -

# Agregar repositorio
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list

# Instalar MongoDB
sudo apt-get update
sudo apt-get install -y mongodb-org

# Iniciar servicio
sudo systemctl start mongod
sudo systemctl enable mongod
```

### 3. Modelo de Datos de MongoDB

#### 3.1 Estructura Jerárquica
```
Database
  └── Collection
      └── Document
          └── Field
```

#### 3.2 Base de Datos
Una base de datos es un contenedor lógico para colecciones. MongoDB puede tener múltiples bases de datos.

#### 3.3 Colección
Una colección es un grupo de documentos. Es similar a una tabla en SQL, pero sin esquema fijo.

#### 3.4 Documento
Un documento es la unidad básica de datos en MongoDB. Es similar a una fila en SQL, pero en formato BSON.

#### 3.5 Campo
Un campo es un par clave-valor dentro de un documento.

### 4. BSON (Binary JSON)

BSON es el formato de serialización binaria que MongoDB usa para almacenar documentos. Es similar a JSON pero con tipos de datos adicionales.

#### 4.1 Tipos de Datos BSON
```javascript
// String
"name": "Juan Pérez"

// Number (Integer)
"age": 25

// Number (Double)
"height": 1.75

// Boolean
"active": true

// Date
"createdAt": new Date()

// ObjectId
"_id": ObjectId("507f1f77bcf86cd799439011")

// Array
"hobbies": ["música", "deportes", "lectura"]

// Null
"middleName": null

// Object
"address": {
  "street": "Calle Mayor 123",
  "city": "Madrid",
  "postalCode": "28001"
}
```

### 5. Operaciones CRUD Básicas

#### 5.1 Crear (Create)

##### Insertar un documento
```javascript
// Insertar un documento en una colección
db.users.insertOne({
  name: "Juan Pérez",
  email: "juan@email.com",
  age: 25,
  createdAt: new Date()
})
```

##### Insertar múltiples documentos
```javascript
// Insertar múltiples documentos
db.users.insertMany([
  {
    name: "María García",
    email: "maria@email.com",
    age: 30,
    createdAt: new Date()
  },
  {
    name: "Carlos López",
    email: "carlos@email.com",
    age: 28,
    createdAt: new Date()
  }
])
```

#### 5.2 Leer (Read)

##### Buscar todos los documentos
```javascript
// Buscar todos los usuarios
db.users.find()

// Buscar con formato legible
db.users.find().pretty()
```

##### Buscar con filtros
```javascript
// Buscar usuarios mayores de 25 años
db.users.find({ age: { $gt: 25 } })

// Buscar por nombre exacto
db.users.find({ name: "Juan Pérez" })

// Buscar por múltiples criterios
db.users.find({ age: { $gte: 25 }, active: true })
```

##### Buscar un documento específico
```javascript
// Buscar el primer usuario
db.users.findOne()

// Buscar el primer usuario mayor de 25 años
db.users.findOne({ age: { $gt: 25 } })
```

#### 5.3 Actualizar (Update)

##### Actualizar un documento
```javascript
// Actualizar edad de un usuario
db.users.updateOne(
  { name: "Juan Pérez" },
  { $set: { age: 26 } }
)
```

##### Actualizar múltiples documentos
```javascript
// Actualizar todos los usuarios activos
db.users.updateMany(
  { active: true },
  { $set: { lastLogin: new Date() } }
)
```

##### Actualizar o insertar (upsert)
```javascript
// Actualizar o crear si no existe
db.users.updateOne(
  { email: "nuevo@email.com" },
  { 
    $set: { 
      name: "Nuevo Usuario",
      createdAt: new Date()
    }
  },
  { upsert: true }
)
```

#### 5.4 Eliminar (Delete)

##### Eliminar un documento
```javascript
// Eliminar un usuario específico
db.users.deleteOne({ name: "Juan Pérez" })
```

##### Eliminar múltiples documentos
```javascript
// Eliminar todos los usuarios inactivos
db.users.deleteMany({ active: false })
```

##### Eliminar todos los documentos
```javascript
// Eliminar todos los usuarios (¡cuidado!)
db.users.deleteMany({})
```

### 6. Operadores de Consulta

#### 6.1 Operadores de Comparación
```javascript
// Mayor que
db.users.find({ age: { $gt: 25 } })

// Mayor o igual que
db.users.find({ age: { $gte: 25 } })

// Menor que
db.users.find({ age: { $lt: 30 } })

// Menor o igual que
db.users.find({ age: { $lte: 30 } })

// No igual
db.users.find({ age: { $ne: 25 } })

// En array
db.users.find({ age: { $in: [25, 30, 35] } })

// No en array
db.users.find({ age: { $nin: [25, 30, 35] } })
```

#### 6.2 Operadores Lógicos
```javascript
// AND (implícito)
db.users.find({ age: { $gt: 25 }, active: true })

// OR
db.users.find({ $or: [{ age: { $lt: 25 } }, { age: { $gt: 30 } }] })

// AND y OR combinados
db.users.find({
  active: true,
  $or: [
    { age: { $lt: 25 } },
    { age: { $gt: 30 } }
  ]
})
```

#### 6.3 Operadores de Array
```javascript
// Elemento en array
db.users.find({ hobbies: "música" })

// Todos los elementos en array
db.users.find({ hobbies: { $all: ["música", "deportes"] } })

// Tamaño del array
db.users.find({ hobbies: { $size: 3 } })

// Elemento en posición específica
db.users.find({ "hobbies.0": "música" })
```

### 7. Proyección y Ordenamiento

#### 7.1 Proyección (Seleccionar campos)
```javascript
// Solo nombre y email
db.users.find({}, { name: 1, email: 1, _id: 0 })

// Excluir campos
db.users.find({}, { password: 0, secretKey: 0 })
```

#### 7.2 Ordenamiento
```javascript
// Ordenar por edad ascendente
db.users.find().sort({ age: 1 })

// Ordenar por edad descendente
db.users.find().sort({ age: -1 })

// Ordenar por múltiples campos
db.users.find().sort({ age: 1, name: 1 })
```

#### 7.3 Límite y Salto
```javascript
// Limitar resultados
db.users.find().limit(10)

// Saltar documentos
db.users.find().skip(20)

// Combinar limit y skip para paginación
db.users.find().skip(20).limit(10)
```

### 8. Índices Básicos

#### 8.1 Crear Índices
```javascript
// Índice simple en campo name
db.users.createIndex({ name: 1 })

// Índice compuesto
db.users.createIndex({ age: 1, active: 1 })

// Índice único
db.users.createIndex({ email: 1 }, { unique: true })

// Índice de texto
db.users.createIndex({ name: "text", description: "text" })
```

#### 8.2 Ver Índices
```javascript
// Ver todos los índices
db.users.getIndexes()

// Ver estadísticas de índices
db.users.getIndexSpecs()
```

#### 8.3 Eliminar Índices
```javascript
// Eliminar índice específico
db.users.dropIndex("name_1")

// Eliminar todos los índices (excepto _id)
db.users.dropIndexes()
```

## 🛠️ Ejercicios Prácticos

### Ejercicio 1: Instalación y Configuración
**Objetivo**: Instalar MongoDB en tu sistema

**Pasos**:
1. Descargar MongoDB Community Server
2. Instalar siguiendo las instrucciones oficiales
3. Crear directorio de datos
4. Iniciar el servicio MongoDB
5. Verificar la instalación

**Resultado esperado**: MongoDB funcionando en tu sistema

---

### Ejercicio 2: Crear Base de Datos y Colecciones
**Objetivo**: Crear una base de datos de biblioteca

**Pasos**:
1. Crear base de datos "library"
2. Crear colección "books"
3. Crear colección "authors"
4. Crear colección "categories"
5. Verificar la estructura

**Resultado esperado**: Base de datos con colecciones creadas

---

### Ejercicio 3: Operaciones CRUD Básicas
**Objetivo**: Implementar operaciones CRUD en la colección books

**Pasos**:
1. Insertar 10 libros con diferentes campos
2. Buscar todos los libros
3. Buscar libros por categoría
4. Actualizar precio de algunos libros
5. Eliminar libros obsoletos

**Resultado esperado**: Dominio de operaciones CRUD básicas

---

### Ejercicio 4: Consultas con Filtros
**Objetivo**: Implementar consultas complejas con filtros

**Pasos**:
1. Buscar libros por rango de precio
2. Buscar libros por múltiples criterios
3. Implementar búsqueda por texto
4. Usar operadores lógicos
5. Crear consultas con arrays

**Resultado esperado**: Consultas complejas funcionando

---

### Ejercicio 5: Trabajo con Arrays y Objetos
**Objetivo**: Manejar datos complejos en MongoDB

**Pasos**:
1. Crear documentos con arrays de géneros
2. Crear documentos con objetos anidados
3. Buscar por elementos de array
4. Actualizar elementos específicos de array
5. Trabajar con objetos anidados

**Resultado esperado**: Dominio de estructuras complejas

---

### Ejercicio 6: Proyección y Ordenamiento
**Objetivo**: Optimizar consultas con proyección y ordenamiento

**Pasos**:
1. Implementar proyección para seleccionar campos
2. Ordenar resultados por diferentes criterios
3. Implementar paginación básica
4. Combinar múltiples operaciones
5. Optimizar consultas de rendimiento

**Resultado esperado**: Consultas optimizadas y paginadas

---

### Ejercicio 7: Índices Básicos
**Objetivo**: Crear y gestionar índices

**Pasos**:
1. Crear índices simples en campos comunes
2. Crear índices compuestos
3. Crear índices únicos
4. Analizar el uso de índices
5. Optimizar consultas con índices

**Resultado esperado**: Sistema de índices configurado

---

### Ejercicio 8: Agregaciones Básicas
**Objetivo**: Implementar agregaciones simples

**Pasos**:
1. Contar documentos en colecciones
2. Agrupar por categorías
3. Calcular promedios de precios
4. Encontrar valores máximos y mínimos
5. Crear reportes básicos

**Resultado esperado**: Agregaciones básicas funcionando

---

### Ejercicio 9: Validación de Datos
**Objetivo**: Implementar validación básica de documentos

**Pasos**:
1. Crear reglas de validación para colecciones
2. Validar tipos de datos
3. Validar campos requeridos
4. Implementar validación de rangos
5. Probar validaciones con datos inválidos

**Resultado esperado**: Sistema de validación configurado

---

### Ejercicio 10: Proyecto Integrador
**Objetivo**: Crear sistema de gestión de biblioteca completo

**Pasos**:
1. Diseñar esquema completo de la biblioteca
2. Implementar todas las operaciones CRUD
3. Crear consultas complejas y reportes
4. Implementar búsqueda y filtros
5. Crear documentación del sistema

**Resultado esperado**: Sistema de biblioteca funcional completo

## 🎯 Proyecto del Módulo: Sistema de Gestión de Biblioteca

### Descripción
Crear un sistema completo de gestión de biblioteca que demuestre todos los conocimientos adquiridos sobre MongoDB básico.

### Funcionalidades Requeridas
- ✅ Gestión de libros (CRUD completo)
- ✅ Gestión de autores
- ✅ Gestión de categorías
- ✅ Sistema de búsqueda avanzada
- ✅ Reportes y estadísticas
- ✅ Validación de datos
- ✅ Interfaz de consola o web básica

### Estructura de Datos
```javascript
// Colección: books
{
  _id: ObjectId(),
  title: "El Señor de los Anillos",
  author: "J.R.R. Tolkien",
  isbn: "978-84-450-7044-2",
  category: "Fantasía",
  price: 29.99,
  stock: 15,
  publishedYear: 1954,
  genres: ["Fantasía", "Aventura", "Épico"],
  description: "Una epopeya fantástica...",
  createdAt: new Date(),
  updatedAt: new Date()
}

// Colección: authors
{
  _id: ObjectId(),
  name: "J.R.R. Tolkien",
  birthYear: 1892,
  deathYear: 1973,
  nationality: "Británica",
  genres: ["Fantasía", "Ficción"],
  books: ["book_id_1", "book_id_2"]
}

// Colección: categories
{
  _id: ObjectId(),
  name: "Fantasía",
  description: "Género literario fantástico",
  parentCategory: null,
  subcategories: ["Fantasía Épica", "Fantasía Urbana"]
}
```

### Tecnologías Utilizadas
- MongoDB Community Server
- MongoDB Shell
- JavaScript para scripts
- HTML/CSS/JavaScript para interfaz web (opcional)

### Entregables
1. Scripts de MongoDB completos
2. Base de datos poblada con datos de ejemplo
3. Consultas de ejemplo documentadas
4. Manual de usuario
5. Presentación del proyecto

## 📝 Quiz de Autoevaluación

### Pregunta 1
¿Qué significa BSON en MongoDB?
- [ ] Binary SQL Object Notation
- [ ] Binary JSON
- [ ] Basic SQL Object Notation
- [ ] Binary String Object Notation

### Pregunta 2
¿Cuál es la estructura jerárquica correcta en MongoDB?
- [ ] Collection → Database → Document → Field
- [ ] Database → Collection → Document → Field
- [ ] Field → Document → Collection → Database
- [ ] Document → Collection → Database → Field

### Pregunta 3
¿Qué operador se usa para "mayor que" en MongoDB?
- [ ] `$gt`
- [ ] `$gte`
- [ ] `$lt`
- [ ] `$lte`

### Pregunta 4
¿Cómo se crea un índice único en MongoDB?
- [ ] `db.collection.createIndex({field: 1})`
- [ ] `db.collection.createIndex({field: 1}, {unique: true})`
- [ ] `db.collection.createUniqueIndex({field: 1})`
- [ ] `db.collection.index({field: 1, unique: true})`

### Pregunta 5
¿Qué comando se usa para ver todos los índices de una colección?
- [ ] `db.collection.showIndexes()`
- [ ] `db.collection.getIndexes()`
- [ ] `db.collection.listIndexes()`
- [ ] `db.collection.indexes()`

## 🔗 Enlaces y Recursos

### 📖 Documentación Oficial
- [MongoDB Documentation](https://docs.mongodb.com/)
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [MongoDB Tutorial](https://docs.mongodb.com/manual/tutorial/)

### 🎥 Tutoriales y Cursos
- [MongoDB University](https://university.mongodb.com/) (Gratuito)
- [MongoDB YouTube Channel](https://www.youtube.com/user/MongoDB)

### 🛠️ Herramientas
- [MongoDB Compass](https://www.mongodb.com/products/compass) (GUI)
- [MongoDB Shell](https://docs.mongodb.com/mongodb-shell/)
- [MongoDB Atlas](https://www.mongodb.com/atlas) (Cloud)

---

## 🚀 Próximo Módulo

**Siguiente**: [junior_3 - Redis y Caché](../junior_3/README.md)

**Tema**: Redis, estructuras de datos, pub/sub, persistencia y sistemas de caché

---

**¡Has completado el segundo módulo! Ahora dominas MongoDB básico y estás listo para Redis.** 🎉
