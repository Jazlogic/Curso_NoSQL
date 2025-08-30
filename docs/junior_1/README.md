# 🔰 junior_1 - Fundamentos NoSQL y Firebase

## 📋 Descripción del Módulo

Este módulo te introduce al mundo de las bases de datos NoSQL y Firebase. Aprenderás los conceptos fundamentales, las diferencias con SQL, y cómo implementar aplicaciones básicas con Firebase Firestore y Authentication.

## 🎯 Objetivos de Aprendizaje

- Comprender qué son las bases de datos NoSQL y sus ventajas
- Identificar los diferentes tipos de bases de datos NoSQL
- Configurar un proyecto Firebase
- Implementar operaciones CRUD con Firestore
- Configurar autenticación de usuarios
- Crear una aplicación de notas completa

## 📚 Contenido Teórico

### 1. ¿Qué son las Bases de Datos NoSQL?

Las bases de datos NoSQL (Not Only SQL) son sistemas de almacenamiento que no siguen el modelo relacional tradicional. Están diseñadas para manejar grandes volúmenes de datos no estructurados o semi-estructurados.

#### Características Principales:
- **Flexibilidad de esquema**: No requieren una estructura fija
- **Escalabilidad horizontal**: Fácil distribución en múltiples servidores
- **Alto rendimiento**: Optimizadas para operaciones específicas
- **Diferentes modelos de datos**: Documentos, grafos, clave-valor, columnar

### 2. Tipos de Bases de Datos NoSQL

#### 2.1 Document Stores (MongoDB, Firestore)
```json
{
  "user": {
    "id": "123",
    "name": "Juan Pérez",
    "email": "juan@email.com",
    "profile": {
      "age": 25,
      "city": "Madrid"
    }
  }
}
```

#### 2.2 Key-Value Stores (Redis, DynamoDB)
```
user:123 -> {name: "Juan", email: "juan@email.com"}
session:abc -> {userId: "123", expires: "2024-12-31"}
```

#### 2.3 Graph Databases (Neo4j)
```
(User)-[FRIENDS_WITH]->(User)
(User)-[LIKES]->(Music)
(Music)-[GENRE]->(Genre)
```

#### 2.4 Column-Family Stores (Cassandra, HBase)
```
Row Key: user123
  Column Family: profile
    name: Juan
    email: juan@email.com
  Column Family: preferences
    theme: dark
    language: es
```

### 3. Firebase: Plataforma de Desarrollo

Firebase es una plataforma de Google que proporciona herramientas para desarrollo de aplicaciones web y móviles.

#### Servicios Principales:
- **Firestore**: Base de datos de documentos en tiempo real
- **Authentication**: Sistema de autenticación de usuarios
- **Cloud Functions**: Funciones serverless
- **Hosting**: Alojamiento web estático
- **Storage**: Almacenamiento de archivos

### 4. Configuración de Firebase

#### 4.1 Crear Proyecto Firebase
1. Ir a [Firebase Console](https://console.firebase.google.com/)
2. Crear nuevo proyecto
3. Habilitar Firestore Database
4. Configurar reglas de seguridad

#### 4.2 Configuración en Aplicación Web
```html
<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/9.x.x/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.x.x/firebase-firestore.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.x.x/firebase-auth.js"></script>

<script>
const firebaseConfig = {
  apiKey: "tu-api-key",
  authDomain: "tu-proyecto.firebaseapp.com",
  projectId: "tu-proyecto",
  storageBucket: "tu-proyecto.appspot.com",
  messagingSenderId: "123456789",
  appId: "tu-app-id"
};

firebase.initializeApp(firebaseConfig);
</script>
```

### 5. Firestore: Base de Datos de Documentos

#### 5.1 Estructura de Datos
```
Colección: users
  Documento: user123
    - name: "Juan Pérez"
    - email: "juan@email.com"
    - createdAt: timestamp
    - profile: {
        age: 25,
        city: "Madrid"
      }

Colección: notes
  Documento: note456
    - title: "Mi primera nota"
    - content: "Contenido de la nota"
    - userId: "user123"
    - createdAt: timestamp
```

#### 5.2 Operaciones CRUD Básicas

##### Crear (Create)
```javascript
// Crear documento con ID automático
const docRef = await addDoc(collection(db, "users"), {
  name: "Juan Pérez",
  email: "juan@email.com",
  createdAt: serverTimestamp()
});

// Crear documento con ID específico
await setDoc(doc(db, "users", "user123"), {
  name: "Juan Pérez",
  email: "juan@email.com"
});
```

##### Leer (Read)
```javascript
// Leer documento específico
const docSnap = await getDoc(doc(db, "users", "user123"));
if (docSnap.exists()) {
  console.log("Usuario:", docSnap.data());
}

// Leer múltiples documentos
const querySnapshot = await getDocs(collection(db, "users"));
querySnapshot.forEach((doc) => {
  console.log(doc.id, " => ", doc.data());
});
```

##### Actualizar (Update)
```javascript
// Actualizar campos específicos
await updateDoc(doc(db, "users", "user123"), {
  age: 26,
  city: "Barcelona"
});

// Actualizar o crear si no existe
await setDoc(doc(db, "users", "user123"), {
  name: "Juan Pérez",
  age: 26
}, { merge: true });
```

##### Eliminar (Delete)
```javascript
// Eliminar documento
await deleteDoc(doc(db, "users", "user123"));
```

### 6. Firebase Authentication

#### 6.1 Métodos de Autenticación
- **Email/Password**: Autenticación tradicional
- **Google Sign-In**: OAuth con Google
- **Facebook Sign-In**: OAuth con Facebook
- **Anonymous**: Usuarios anónimos
- **Phone**: Verificación por SMS
- **Custom Tokens**: Para integración con sistemas externos
- **Multi-Factor Authentication (MFA)**: Seguridad adicional

#### 6.2 Implementación Básica
```javascript
// Registro con email/password
const createUser = async (email, password) => {
  try {
    const userCredential = await createUserWithEmailAndPassword(auth, email, password);
    const user = userCredential.user;
    console.log("Usuario creado:", user.uid);
    
    // Crear perfil en Firestore
    await setDoc(doc(db, "users", user.uid), {
      email: user.email,
      createdAt: serverTimestamp(),
      lastLogin: serverTimestamp()
    });
  } catch (error) {
    console.error("Error:", error.message);
  }
};

// Inicio de sesión
const signIn = async (email, password) => {
  try {
    const userCredential = await signInWithEmailAndPassword(auth, email, password);
    const user = userCredential.user;
    console.log("Usuario conectado:", user.uid);
    
    // Actualizar último login
    await updateDoc(doc(db, "users", user.uid), {
      lastLogin: serverTimestamp()
    });
  } catch (error) {
    console.error("Error:", error.message);
  }
};

// Cerrar sesión
const signOut = async () => {
  await signOut(auth);
  console.log("Usuario desconectado");
};
```

#### 6.3 Estado de Autenticación
```javascript
// Escuchar cambios en el estado de autenticación
onAuthStateChanged(auth, (user) => {
  if (user) {
    console.log("Usuario conectado:", user.uid);
    // Usuario está conectado
  } else {
    console.log("Usuario desconectado");
    // Usuario no está conectado
  }
});
```

#### 6.4 Autenticación Avanzada
```javascript
// Verificación de email
const sendEmailVerification = async () => {
  try {
    await sendEmailVerification(auth.currentUser);
    console.log("Email de verificación enviado");
  } catch (error) {
    console.error("Error:", error.message);
  }
};

// Cambio de contraseña
const changePassword = async (newPassword) => {
  try {
    await updatePassword(auth.currentUser, newPassword);
    console.log("Contraseña actualizada");
  } catch (error) {
    console.error("Error:", error.message);
  }
};

// Envío de reset de contraseña
const sendPasswordReset = async (email) => {
  try {
    await sendPasswordResetEmail(auth, email);
    console.log("Email de reset enviado");
  } catch (error) {
    console.error("Error:", error.message);
  }
};
```

### 7. Consultas Avanzadas en Firestore

#### 7.1 Consultas con Filtros
```javascript
// Consulta con filtro simple
const q1 = query(collection(db, "users"), where("age", ">=", 18));

// Consulta con múltiples filtros
const q2 = query(
  collection(db, "users"), 
  where("age", ">=", 18),
  where("city", "==", "Madrid")
);

// Consulta con array-contains
const q3 = query(
  collection(db, "users"), 
  where("skills", "array-contains", "JavaScript")
);

// Consulta con array-contains-any
const q4 = query(
  collection(db, "users"), 
  where("skills", "array-contains-any", ["JavaScript", "Python", "C#"])
);
```

#### 7.2 Ordenamiento y Paginación
```javascript
// Ordenamiento simple
const q5 = query(collection(db, "users"), orderBy("name", "asc"));

// Ordenamiento múltiple
const q6 = query(
  collection(db, "users"), 
  orderBy("age", "desc"),
  orderBy("name", "asc")
);

// Paginación con limit
const q7 = query(
  collection(db, "users"), 
  orderBy("createdAt", "desc"),
  limit(10)
);

// Paginación con startAfter
const lastDoc = querySnapshot.docs[querySnapshot.docs.length - 1];
const nextPage = query(
  collection(db, "users"), 
  orderBy("createdAt", "desc"),
  startAfter(lastDoc),
  limit(10)
);
```

#### 7.3 Consultas Compuestas
```javascript
// Consulta con filtros y ordenamiento
const q8 = query(
  collection(db, "users"),
  where("age", ">=", 18),
  where("city", "==", "Madrid"),
  orderBy("age", "desc"),
  limit(20)
);

// Consulta con in
const q9 = query(
  collection(db, "users"),
  where("city", "in", ["Madrid", "Barcelona", "Valencia"])
);
```

### 8. Reglas de Seguridad Avanzadas

#### 8.1 Reglas Básicas
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Solo usuarios autenticados pueden leer/escribir
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

#### 8.2 Reglas por Propietario
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Usuarios solo pueden acceder a sus propios documentos
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Notas solo pueden ser accedidas por su propietario
    match /notes/{noteId} {
      allow read, write: if request.auth != null && 
        request.auth.uid == resource.data.userId;
    }
  }
}
```

#### 8.3 Reglas con Validación de Datos
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow create: if request.auth != null && 
        request.auth.uid == userId &&
        request.resource.data.keys().hasAll(['email', 'name']) &&
        request.resource.data.email is string &&
        request.resource.data.name is string &&
        request.resource.data.name.size() > 0;
        
      allow update: if request.auth != null && 
        request.auth.uid == userId &&
        request.resource.data.diff(resource.data).affectedKeys()
          .hasOnly(['name', 'age', 'city']);
    }
  }
}
```

### 9. Integración con .NET

#### 9.1 Configuración en .NET
```csharp
// Instalar paquete NuGet
// Install-Package Google.Cloud.Firestore

// Configuración
using Google.Cloud.Firestore;

var db = FirestoreDb.Create("tu-proyecto-id");

// Configuración con credenciales
var credential = GoogleCredential.FromFile("path/to/service-account.json");
var db = FirestoreDb.Create("tu-proyecto-id", credential);
```

#### 9.2 Operaciones CRUD en .NET
```csharp
// Crear documento
var user = new User
{
    Name = "Juan Pérez",
    Email = "juan@email.com",
    Age = 25,
    CreatedAt = Timestamp.FromDateTime(DateTime.UtcNow)
};

var docRef = await db.Collection("users").AddAsync(user);

// Leer documento
var snapshot = await db.Collection("users").Document("userId").GetSnapshotAsync();
if (snapshot.Exists)
{
    var userData = snapshot.ConvertTo<User>();
    Console.WriteLine($"Usuario: {userData.Name}");
}

// Actualizar documento
var updates = new Dictionary<string, object>
{
    { "Age", 26 },
    { "LastUpdated", Timestamp.FromDateTime(DateTime.UtcNow) }
};
await db.Collection("users").Document("userId").UpdateAsync(updates);

// Eliminar documento
await db.Collection("users").Document("userId").DeleteAsync();
```

#### 9.3 Consultas en .NET
```csharp
// Consulta con filtros
var query = db.Collection("users")
    .WhereGreaterThanOrEqualTo("Age", 18)
    .WhereEqualTo("City", "Madrid")
    .OrderByDescending("Age")
    .Limit(10);

var snapshot = await query.GetSnapshotAsync();
foreach (var doc in snapshot.Documents)
{
    var user = doc.ConvertTo<User>();
    Console.WriteLine($"Usuario: {user.Name}, Edad: {user.Age}");
}
```

### 10. Offline Support y Sincronización

#### 10.1 Configuración Offline
```javascript
// Habilitar persistencia offline
enableNetwork(db);
enableIndexedDbPersistence(db);

// Escuchar cambios de conectividad
onSnapshot(doc(db, "users", "userId"), (doc) => {
  console.log("Documento actualizado:", doc.data());
}, (error) => {
  console.error("Error:", error);
});
```

#### 10.2 Manejo de Estados Offline
```javascript
// Verificar estado de conectividad
const unsubscribe = onSnapshot(doc(db, "users", "userId"), (doc) => {
  if (doc.metadata.hasPendingWrites) {
    console.log("Cambios pendientes de sincronización");
  } else {
    console.log("Documento sincronizado");
  }
});
```

## 🛠️ Ejercicios Prácticos

### Ejercicio 1: Configuración de Firebase
**Objetivo**: Configurar un proyecto Firebase desde cero

**Pasos**:
1. Crear cuenta en Firebase Console
2. Crear nuevo proyecto
3. Habilitar Firestore Database
4. Configurar reglas de seguridad básicas
5. Obtener configuración de la aplicación

**Resultado esperado**: Proyecto Firebase configurado y listo para usar

---

### Ejercicio 2: Operaciones CRUD Básicas
**Objetivo**: Implementar todas las operaciones CRUD en Firestore

**Pasos**:
1. Crear colección "products"
2. Agregar 5 productos con diferentes campos
3. Leer todos los productos
4. Actualizar 2 productos
5. Eliminar 1 producto

**Resultado esperado**: Aplicación que demuestra CRUD completo

---

### Ejercicio 3: Sistema de Usuarios
**Objetivo**: Crear sistema de gestión de usuarios

**Pasos**:
1. Crear colección "users"
2. Implementar registro de usuarios
3. Implementar inicio de sesión
4. Crear perfil de usuario
5. Actualizar información del perfil

**Resultado esperado**: Sistema de usuarios funcional

---

### Ejercicio 4: Aplicación de Notas
**Objetivo**: Crear aplicación de notas completa

**Pasos**:
1. Diseñar estructura de datos para notas
2. Implementar creación de notas
3. Implementar listado de notas
4. Implementar edición de notas
5. Implementar eliminación de notas

**Resultado esperado**: Aplicación de notas funcional

---

### Ejercicio 5: Autenticación con Google
**Objetivo**: Implementar autenticación con Google

**Pasos**:
1. Configurar Google Sign-In en Firebase
2. Implementar botón de login con Google
3. Manejar estado de autenticación
4. Mostrar información del usuario
5. Implementar logout

**Resultado esperado**: Autenticación con Google funcional

---

### Ejercicio 6: Reglas de Seguridad
**Objetivo**: Configurar reglas de seguridad en Firestore

**Pasos**:
1. Crear reglas básicas de lectura/escritura
2. Implementar reglas por usuario autenticado
3. Implementar reglas por propietario del documento
4. Probar reglas de seguridad
5. Optimizar reglas para rendimiento

**Resultado esperado**: Reglas de seguridad configuradas y probadas

---

### Ejercicio 7: Consultas Avanzadas
**Objetivo**: Implementar consultas complejas en Firestore

**Pasos**:
1. Crear consultas con filtros
2. Implementar ordenamiento
3. Implementar paginación
4. Crear consultas compuestas
5. Optimizar consultas con índices

**Resultado esperado**: Sistema de consultas avanzadas

---

### Ejercicio 8: Tiempo Real
**Objetivo**: Implementar actualizaciones en tiempo real

**Pasos**:
1. Configurar listeners en tiempo real
2. Implementar actualizaciones automáticas
3. Manejar desconexiones
4. Optimizar listeners
5. Implementar offline support

**Resultado esperado**: Aplicación con actualizaciones en tiempo real

---

### Ejercicio 9: Manejo de Errores
**Objetivo**: Implementar manejo robusto de errores

**Pasos**:
1. Identificar tipos de errores comunes
2. Implementar try-catch blocks
3. Crear mensajes de error amigables
4. Implementar retry logic
5. Logging de errores

**Resultado esperado**: Aplicación robusta con manejo de errores

---

### Ejercicio 10: Proyecto Integrador
**Objetivo**: Crear aplicación completa de gestión de tareas

**Pasos**:
1. Diseñar arquitectura de la aplicación
2. Implementar autenticación de usuarios
3. Crear sistema de tareas con CRUD
4. Implementar filtros y búsqueda
5. Agregar funcionalidades adicionales

**Resultado esperado**: Aplicación completa de gestión de tareas

---

### Ejercicio 11: Sistema de Chat en Tiempo Real
**Objetivo**: Implementar chat en tiempo real con Firestore

**Pasos**:
1. Crear colección "chats" y "messages"
2. Implementar listeners en tiempo real
3. Crear sistema de salas de chat
4. Implementar indicadores de "escribiendo..."
5. Agregar notificaciones push

**Resultado esperado**: Sistema de chat funcional en tiempo real

---

### Ejercicio 12: Sistema de Notificaciones
**Objetivo**: Crear sistema de notificaciones con Firebase

**Pasos**:
1. Configurar Firebase Cloud Messaging
2. Implementar tokens de dispositivo
3. Crear sistema de suscripciones
4. Enviar notificaciones push
5. Manejar notificaciones en primer plano

**Resultado esperado**: Sistema de notificaciones push completo

---

### Ejercicio 13: Analytics y Métricas
**Objetivo**: Implementar sistema de analytics con Firebase

**Pasos**:
1. Configurar Firebase Analytics
2. Implementar eventos personalizados
3. Crear dashboard de métricas
4. Analizar comportamiento de usuarios
5. Generar reportes automáticos

**Resultado esperado**: Sistema de analytics funcional

---

### Ejercicio 14: Integración con .NET Core
**Objetivo**: Crear API REST con .NET Core y Firestore

**Pasos**:
1. Crear proyecto ASP.NET Core Web API
2. Configurar Google.Cloud.Firestore
3. Implementar controladores CRUD
4. Agregar validación de datos
5. Implementar autenticación JWT

**Resultado esperado**: API REST funcional con .NET Core

---

### Ejercicio 15: Sistema de Archivos
**Objetivo**: Implementar almacenamiento de archivos con Firebase Storage

**Pasos**:
1. Configurar Firebase Storage
2. Implementar subida de archivos
3. Crear sistema de permisos
4. Implementar compresión de imágenes
5. Crear CDN personalizado

**Resultado esperado**: Sistema de archivos completo

## 🎯 Proyecto del Módulo: Aplicación de Notas con Firebase

### Descripción
Crear una aplicación web completa de notas que permita a los usuarios registrarse, iniciar sesión, crear, editar y eliminar notas personales.

### Funcionalidades Requeridas
- ✅ Registro e inicio de sesión de usuarios
- ✅ Creación de notas con título y contenido
- ✅ Edición de notas existentes
- ✅ Eliminación de notas
- ✅ Listado de notas del usuario
- ✅ Búsqueda de notas
- ✅ Interfaz responsive y amigable

### Estructura de Datos
```javascript
// Colección: users
{
  uid: "user123",
  email: "usuario@email.com",
  displayName: "Usuario",
  createdAt: timestamp
}

// Colección: notes
{
  id: "note456",
  userId: "user123",
  title: "Título de la nota",
  content: "Contenido de la nota",
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### Tecnologías Utilizadas
- HTML5, CSS3, JavaScript
- Firebase Firestore
- Firebase Authentication
- Bootstrap o CSS personalizado

### Entregables
1. Código fuente completo
2. Documentación de la API
3. Manual de usuario
4. Presentación del proyecto

## 📝 Quiz de Autoevaluación

### Pregunta 1
¿Cuál es la principal diferencia entre SQL y NoSQL?
- [ ] NoSQL no soporta transacciones
- [ ] NoSQL no tiene esquema fijo
- [ ] NoSQL es más lento
- [ ] NoSQL no soporta consultas

### Pregunta 2
¿Qué tipo de base de datos es Firestore?
- [ ] Key-Value Store
- [ ] Document Store
- [ ] Graph Database
- [ ] Column-Family Store

### Pregunta 3
¿Cuál es la función correcta para crear un documento en Firestore?
- [ ] `createDoc()`
- [ ] `addDoc()`
- [ ] `setDoc()`
- [ ] `insertDoc()`

### Pregunta 4
¿Cómo se implementa la autenticación anónima en Firebase?
- [ ] `signInAnonymously()`
- [ ] `createAnonymousUser()`
- [ ] `loginAnonymously()`
- [ ] No es posible

### Pregunta 5
¿Qué son las reglas de seguridad en Firestore?
- [ ] Configuraciones de rendimiento
- [ ] Reglas de validación de datos
- [ ] Reglas de acceso y permisos
- [ ] Configuraciones de backup

## 🔗 Enlaces y Recursos

### 📖 Documentación Oficial
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firestore Documentation](https://firebase.google.com/docs/firestore)
- [Firebase Authentication](https://firebase.google.com/docs/auth)

### 🎥 Tutoriales y Cursos
- [Firebase Codelab](https://firebase.google.com/codelabs)
- [Firebase YouTube Channel](https://www.youtube.com/user/Firebase)

### 🛠️ Herramientas
- [Firebase Console](https://console.firebase.google.com/)
- [Firebase Emulator](https://firebase.google.com/docs/emulator-suite)

---

## 🚀 Próximo Módulo

**Siguiente**: [junior_2 - MongoDB Básico](../junior_2/README.md)

**Tema**: Document Store con MongoDB, operaciones CRUD, BSON, agregaciones básicas

---

**¡Has completado el primer módulo! Ahora tienes una base sólida en NoSQL y Firebase.** 🎉
