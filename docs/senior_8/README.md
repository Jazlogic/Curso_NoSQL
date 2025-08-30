# Módulo Senior 8: DevOps y CI/CD para Sistemas NoSQL Distribuidos

## Descripción del Módulo
En este módulo avanzado aprenderás a implementar DevOps y CI/CD para sistemas NoSQL distribuidos. Aprenderás sobre automatización de despliegues, infraestructura como código, monitoreo continuo, testing automatizado y estrategias de deployment para sistemas de alta disponibilidad.

## Objetivos de Aprendizaje
- Implementar pipelines de CI/CD para sistemas NoSQL
- Automatizar despliegues con infraestructura como código
- Configurar monitoreo continuo y alertas
- Implementar testing automatizado y blue-green deployments
- Gestionar configuraciones y secretos de manera segura

## Contenido del Módulo

### 1. Fundamentos de DevOps para NoSQL

#### Pipeline de CI/CD Completo
```yaml
# .github/workflows/nosql-pipeline.yml
name: NoSQL CI/CD Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '8.0.x'
      - name: Run Tests
        run: dotnet test --collect:"XPlat Code Coverage"
      - name: Upload Coverage
        uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Application
        run: dotnet build --configuration Release
      - name: Build Docker Images
        run: |
          docker build -t mussikon-api:${{ github.sha }} .
          docker build -t mussikon-worker:${{ github.sha }} ./Worker

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy to Staging
        run: |
          kubectl set image deployment/mussikon-api api=mussikon-api:${{ github.sha }}
          kubectl set image deployment/mussikon-worker worker=mussikon-worker:${{ github.sha }}

  deploy-production:
    needs: [build, deploy-staging]
    runs-on: ubuntu-latest
    environment: production
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Production
        run: |
          kubectl set image deployment/mussikon-api api=mussikon-api:${{ github.sha }}
          kubectl set image deployment/mussikon-worker worker=mussikon-worker:${{ github.sha }}
```

### 2. Infraestructura como Código

#### Terraform para NoSQL
```hcl
# infrastructure/main.tf
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# MongoDB Atlas Cluster
resource "mongodbatlas_cluster" "mussikon_cluster" {
  project_id = var.atlas_project_id
  name       = "mussikon-cluster"

  cluster_type = "REPLICASET"
  replication_specs {
    num_shards = 1
    regions_config {
      region_name     = "US_EAST_1"
      electable_nodes = 3
      priority       = 7
      read_only_nodes = 0
    }
  }

  provider_name               = "AWS"
  provider_region_name       = "US_EAST_1"
  provider_instance_size_name = "M30"
}

# Redis ElastiCache
resource "aws_elasticache_cluster" "mussikon_redis" {
  cluster_id           = "mussikon-redis"
  engine               = "redis"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  port                 = 6379
  security_group_ids   = [aws_security_group.redis_sg.id]
  subnet_group_name    = aws_elasticache_subnet_group.redis.name
}

# Elasticsearch Domain
resource "aws_elasticsearch_domain" "mussikon_elasticsearch" {
  domain_name           = "mussikon-search"
  elasticsearch_version = "7.10"

  cluster_config {
    instance_type            = "t3.small.elasticsearch"
    instance_count          = 2
    zone_awareness_enabled = true

    zone_awareness_config {
      availability_zone_count = 2
    }
  }

  ebs_options {
    ebs_enabled = true
    volume_size = 20
  }

  encrypt_at_rest {
    enabled = true
  }

  node_to_node_encryption {
    enabled = true
  }

  domain_endpoint_options {
    enforce_https       = true
    tls_security_policy = "Policy-Min-TLS-1-2-2019-07"
  }
}
```

### 3. Kubernetes y Helm

#### Helm Charts para NoSQL
```yaml
# charts/mussikon/values.yaml
apiVersion: v2
name: mussikon
description: Musical platform with NoSQL databases
version: 1.0.0

api:
  replicaCount: 3
  image:
    repository: mussikon/api
    tag: latest
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi

worker:
  replicaCount: 2
  image:
    repository: mussikon/worker
    tag: latest
  resources:
    limits:
      cpu: 1000m
      memory: 1Gi
    requests:
      cpu: 500m
      memory: 512Mi

databases:
  mongodb:
    enabled: true
    replicaCount: 3
    persistence:
      enabled: true
      size: 10Gi
  
  redis:
    enabled: true
    replicaCount: 3
    persistence:
      enabled: true
      size: 5Gi
  
  elasticsearch:
    enabled: true
    replicaCount: 3
    persistence:
      enabled: true
      size: 20Gi

monitoring:
  prometheus:
    enabled: true
  grafana:
    enabled: true
    adminPassword: admin
```

### 4. Monitoreo Continuo

#### Prometheus y Grafana
```yaml
# monitoring/prometheus-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
      evaluation_interval: 15s

    rule_files:
      - "rules/*.yml"

    scrape_configs:
      - job_name: 'mussikon-api'
        static_configs:
          - targets: ['mussikon-api:80']
        metrics_path: '/metrics'
        scrape_interval: 10s

      - job_name: 'mussikon-worker'
        static_configs:
          - targets: ['mussikon-worker:80']
        metrics_path: '/metrics'
        scrape_interval: 10s

      - job_name: 'mongodb'
        static_configs:
          - targets: ['mongodb-exporter:9216']
        scrape_interval: 30s

      - job_name: 'redis'
        static_configs:
          - targets: ['redis-exporter:9121']
        scrape_interval: 30s

      - job_name: 'elasticsearch'
        static_configs:
          - targets: ['elasticsearch-exporter:9114']
        scrape_interval: 30s
```

#### Alertas de Prometheus
```yaml
# monitoring/alerts.yaml
groups:
  - name: mussikon_alerts
    rules:
      - alert: HighResponseTime
        expr: http_request_duration_seconds > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High response time detected"
          description: "Response time is {{ $value }}s"

      - alert: DatabaseConnectionFailure
        expr: mongodb_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "MongoDB connection failed"
          description: "Cannot connect to MongoDB"

      - alert: HighMemoryUsage
        expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes > 0.9
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanizePercentage }}"
```

### 5. Testing Automatizado

#### Tests de Integración
```csharp
[TestFixture]
public class NoSQLIntegrationTests
{
    private IContainer _container;
    private IMongoDatabase _mongoDatabase;
    private IDatabase _redisDatabase;
    private ElasticClient _elasticsearchClient;

    [OneTimeSetUp]
    public async Task SetupAsync()
    {
        // Configurar contenedores de prueba
        var builder = new ContainerBuilder()
            .WithImage("mongo:6.0")
            .WithName("test-mongodb")
            .WithPortBinding(27017, 27017);

        var redisBuilder = new ContainerBuilder()
            .WithImage("redis:7-alpine")
            .WithName("test-redis")
            .WithPortBinding(6379, 6379);

        _container = await builder.BuildAsync();
        await redisBuilder.BuildAsync();

        // Conectar a bases de datos de prueba
        var mongoClient = new MongoClient("mongodb://localhost:27017");
        _mongoDatabase = mongoClient.GetDatabase("test_mussikon");

        var redisConnection = ConnectionMultiplexer.Connect("localhost:6379");
        _redisDatabase = redisConnection.GetDatabase();

        var elasticSettings = new ConnectionSettings(new Uri("http://localhost:9200"));
        _elasticsearchClient = new ElasticClient(elasticSettings);
    }

    [Test]
    public async Task UserCreation_ShouldPersistInAllDatabases()
    {
        // Arrange
        var user = new User
        {
            Id = Guid.NewGuid(),
            Username = "testuser",
            Email = "test@test.com"
        };

        // Act
        await CreateUserInAllDatabasesAsync(user);

        // Assert
        var mongoUser = await GetUserFromMongoAsync(user.Id);
        var redisUser = await GetUserFromRedisAsync(user.Id);
        var elasticUser = await GetUserFromElasticsearchAsync(user.Id);

        Assert.That(mongoUser, Is.Not.Null);
        Assert.That(redisUser, Is.Not.Null);
        Assert.That(elasticUser, Is.Not.Null);
    }

    [OneTimeTearDown]
    public async Task CleanupAsync()
    {
        await _container.DisposeAsync();
    }
}
```

### 6. Blue-Green Deployment

#### Estrategia de Deployment
```csharp
public class BlueGreenDeploymentService
{
    private readonly IKubernetesClient _kubernetesClient;
    private readonly ILoadBalancerService _loadBalancerService;
    private readonly IHealthCheckService _healthCheckService;

    public async Task<DeploymentResult> DeployAsync(DeploymentRequest request)
    {
        var deploymentResult = new DeploymentResult();

        try
        {
            // 1. Identificar versión actual (Blue)
            var currentVersion = await GetCurrentVersionAsync();
            var newVersion = request.NewVersion;

            // 2. Desplegar nueva versión (Green)
            await DeployNewVersionAsync(newVersion);

            // 3. Verificar salud de la nueva versión
            var healthCheck = await _healthCheckService.VerifyHealthAsync(newVersion);
            if (!healthCheck.IsHealthy)
            {
                throw new DeploymentException("New version health check failed");
            }

            // 4. Cambiar tráfico a nueva versión
            await _loadBalancerService.SwitchTrafficAsync(newVersion);

            // 5. Verificar que el cambio fue exitoso
            var trafficSwitch = await VerifyTrafficSwitchAsync(newVersion);
            if (!trafficSwitch.Success)
            {
                // Rollback automático
                await RollbackToVersionAsync(currentVersion);
                throw new DeploymentException("Traffic switch failed, rolled back");
            }

            // 6. Limpiar versión anterior
            await CleanupOldVersionAsync(currentVersion);

            deploymentResult.Success = true;
            deploymentResult.NewVersion = newVersion;
            deploymentResult.DeploymentTime = DateTime.UtcNow;
        }
        catch (Exception ex)
        {
            deploymentResult.Success = false;
            deploymentResult.ErrorMessage = ex.Message;
            await RollbackDeploymentAsync(request);
        }

        return deploymentResult;
    }

    private async Task RollbackDeploymentAsync(DeploymentRequest request)
    {
        // Implementar rollback automático
        var currentVersion = await GetCurrentVersionAsync();
        await _loadBalancerService.SwitchTrafficAsync(currentVersion);
        await CleanupNewVersionAsync(request.NewVersion);
    }
}
```

### 7. Gestión de Configuraciones

#### Configuración Centralizada
```json
{
  "Database": {
    "MongoDB": {
      "ConnectionString": "${MONGODB_CONNECTION_STRING}",
      "DatabaseName": "${MONGODB_DATABASE_NAME}",
      "MaxConnectionPoolSize": 100
    },
    "Redis": {
      "ConnectionString": "${REDIS_CONNECTION_STRING}",
      "Database": 0,
      "ConnectTimeout": 5000
    },
    "Elasticsearch": {
      "Url": "${ELASTICSEARCH_URL}",
      "DefaultIndex": "${ELASTICSEARCH_DEFAULT_INDEX}",
      "Username": "${ELASTICSEARCH_USERNAME}",
      "Password": "${ELASTICSEARCH_PASSWORD}"
    }
  },
  "Security": {
    "JWT": {
      "SecretKey": "${JWT_SECRET_KEY}",
      "Issuer": "${JWT_ISSUER}",
      "Audience": "${JWT_AUDIENCE}",
      "ExpirationMinutes": 60
    }
  },
  "Monitoring": {
    "Metrics": {
      "Enabled": true,
      "CollectionInterval": "00:00:15"
    },
    "Logging": {
      "Level": "${LOG_LEVEL}",
      "OutputFormat": "json"
    }
  }
}
```

#### Gestión de Secretos
```csharp
public class SecretManagementService
{
    private readonly ISecretProvider _secretProvider;
    private readonly IConfigurationService _configurationService;

    public async Task<string> GetSecretAsync(string secretName)
    {
        // Intentar obtener desde proveedor de secretos
        var secret = await _secretProvider.GetSecretAsync(secretName);
        if (!string.IsNullOrEmpty(secret))
        {
            return secret;
        }

        // Fallback a variables de entorno
        var environmentSecret = Environment.GetEnvironmentVariable(secretName);
        if (!string.IsNullOrEmpty(environmentSecret))
        {
            return environmentSecret;
        }

        throw new SecretNotFoundException($"Secret {secretName} not found");
    }

    public async Task<Dictionary<string, string>> GetAllSecretsAsync()
    {
        var secrets = new Dictionary<string, string>();
        var secretNames = await _configurationService.GetSecretNamesAsync();

        foreach (var secretName in secretNames)
        {
            try
            {
                var secretValue = await GetSecretAsync(secretName);
                secrets[secretName] = secretValue;
            }
            catch (SecretNotFoundException)
            {
                // Log warning but continue
                Console.WriteLine($"Warning: Secret {secretName} not found");
            }
        }

        return secrets;
    }
}
```

### 8. Automatización de Operaciones

#### Operaciones Automatizadas
```csharp
public class AutomatedOperationsService
{
    private readonly IBackupService _backupService;
    private readonly IMaintenanceService _maintenanceService;
    private readonly IScalingService _scalingService;

    public async Task StartAutomatedOperationsAsync()
    {
        // Programar operaciones automáticas
        await ScheduleBackupOperationsAsync();
        await ScheduleMaintenanceOperationsAsync();
        await ScheduleScalingOperationsAsync();
    }

    private async Task ScheduleBackupOperationsAsync()
    {
        // Backup diario de MongoDB
        var mongoBackupJob = new CronJob
        {
            Name = "mongodb-daily-backup",
            Schedule = "0 2 * * *", // 2 AM daily
            Action = async () => await _backupService.CreateMongoBackupAsync()
        };

        // Backup semanal de Elasticsearch
        var elasticBackupJob = new CronJob
        {
            Name = "elasticsearch-weekly-backup",
            Schedule = "0 3 * * 0", // 3 AM every Sunday
            Action = async () => await _backupService.CreateElasticsearchBackupAsync()
        };

        await ScheduleJobAsync(mongoBackupJob);
        await ScheduleJobAsync(elasticBackupJob);
    }

    private async Task ScheduleMaintenanceOperationsAsync()
    {
        // Limpieza de logs antiguos
        var logCleanupJob = new CronJob
        {
            Name = "log-cleanup",
            Schedule = "0 4 * * *", // 4 AM daily
            Action = async () => await _maintenanceService.CleanupOldLogsAsync()
        };

        // Optimización de índices
        var indexOptimizationJob = new CronJob
        {
            Name = "index-optimization",
            Schedule = "0 5 * * 0", // 5 AM every Sunday
            Action = async () => await _maintenanceService.OptimizeIndexesAsync()
        };

        await ScheduleJobAsync(logCleanupJob);
        await ScheduleJobAsync(indexOptimizationJob);
    }
}
```

### 9. Implementación Práctica

#### Docker Compose para Desarrollo
```yaml
# docker-compose.yml
version: '3.8'

services:
  mongodb:
    image: mongo:6.0
    container_name: mussikon-mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongodb_data:/data/db
      - ./scripts/init-mongo.js:/docker-entrypoint-initdb.d/init-mongo.js:ro

  redis:
    image: redis:7-alpine
    container_name: mussikon-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0
    container_name: mussikon-elasticsearch
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data

  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: mussikon-api
    ports:
      - "5000:80"
    depends_on:
      - mongodb
      - redis
      - elasticsearch
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - MONGODB_CONNECTION_STRING=mongodb://admin:password@mongodb:27017
      - REDIS_CONNECTION_STRING=redis:6379
      - ELASTICSEARCH_URL=http://elasticsearch:9200

volumes:
  mongodb_data:
  redis_data:
  elasticsearch_data:
```

### 10. Testing y Validación

#### Tests de Performance
```csharp
[TestFixture]
public class PerformanceTests
{
    [Test]
    public async Task DatabaseOperations_ShouldMeetPerformanceRequirements()
    {
        // Arrange
        var performanceTester = new DatabasePerformanceTester();
        var testData = GenerateTestData(1000);

        // Act & Assert
        var writePerformance = await performanceTester.TestWritePerformanceAsync(testData);
        Assert.That(writePerformance.AverageLatency, Is.LessThan(TimeSpan.FromMilliseconds(100)));

        var readPerformance = await performanceTester.TestReadPerformanceAsync(testData);
        Assert.That(readPerformance.AverageLatency, Is.LessThan(TimeSpan.FromMilliseconds(50)));

        var concurrentPerformance = await performanceTester.TestConcurrentPerformanceAsync(100);
        Assert.That(concurrentPerformance.SuccessRate, Is.GreaterThan(0.99));
    }
}
```

## Ejercicios Prácticos

### Ejercicio 1: Pipeline CI/CD
Implementa un pipeline completo de CI/CD para una aplicación NoSQL.

### Ejercicio 2: Infraestructura como Código
Crea scripts de Terraform para desplegar infraestructura NoSQL.

### Ejercicio 3: Helm Charts
Desarrolla charts de Helm para desplegar aplicaciones NoSQL en Kubernetes.

### Ejercicio 4: Monitoreo
Configura Prometheus y Grafana para monitorear sistemas NoSQL.

### Ejercicio 5: Testing Automatizado
Implementa tests de integración para bases de datos NoSQL.

### Ejercicio 6: Blue-Green Deployment
Crea un sistema de deployment blue-green para aplicaciones NoSQL.

### Ejercicio 7: Gestión de Secretos
Implementa un sistema seguro de gestión de secretos y configuraciones.

### Ejercicio 8: Operaciones Automatizadas
Automatiza operaciones de mantenimiento y backup.

### Ejercicio 9: Docker y Kubernetes
Configura contenedores y despliegues en Kubernetes.

### Ejercicio 10: Sistema Completo
Construye un sistema DevOps completo para una plataforma musical NoSQL.

## Proyecto del Módulo

### Plataforma Musical DevOps
Construye una plataforma musical completa con:
- Pipeline CI/CD automatizado
- Infraestructura como código
- Monitoreo continuo
- Testing automatizado
- Deployment automatizado
- Operaciones automatizadas

## Evaluación

### Criterios de Evaluación
- Pipeline CI/CD funcional
- Infraestructura como código implementada
- Monitoreo y alertas configurados
- Testing automatizado implementado
- Deployment automatizado funcional
- Gestión de secretos segura

### Preguntas de Evaluación
1. ¿Cómo diseñarías un pipeline CI/CD para un sistema NoSQL distribuido?
2. ¿Qué estrategias usarías para automatizar el despliegue de infraestructura?
3. ¿Cómo implementarías monitoreo continuo para múltiples bases de datos?
4. ¿Qué técnicas usarías para testing automatizado de sistemas NoSQL?

## Recursos Adicionales

### Documentación Oficial
- [Terraform Documentation](https://www.terraform.io/docs)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)

### Herramientas
- Terraform para infraestructura como código
- Kubernetes para orquestación
- Helm para gestión de charts
- Prometheus para monitoreo
- Grafana para visualización

### Próximos Pasos
En el siguiente módulo aprenderás sobre el proyecto final completo de la plataforma musical MussikOn.
