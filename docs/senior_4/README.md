# Módulo Senior 4: Seguridad y Compliance en Sistemas NoSQL Distribuidos

## Descripción del Módulo
En este módulo avanzado aprenderás sobre seguridad, privacidad y compliance en sistemas NoSQL distribuidos. Aprenderás a implementar autenticación, autorización, encriptación, auditoría y cumplimiento de regulaciones como GDPR, HIPAA y SOX en entornos NoSQL complejos.

## Objetivos de Aprendizaje
- Implementar sistemas de autenticación y autorización robustos
- Aplicar técnicas de encriptación en reposo y en tránsito
- Diseñar sistemas de auditoría y logging comprehensivos
- Implementar compliance con regulaciones de privacidad
- Aplicar mejores prácticas de seguridad en sistemas distribuidos

## Contenido del Módulo

### 1. Fundamentos de Seguridad en NoSQL

#### Amenazas Comunes en Sistemas NoSQL
Los sistemas NoSQL distribuidos enfrentan amenazas únicas de seguridad:

```yaml
# Amenazas Principales
Threats:
  Data_Breaches:
    - Inyección de consultas
    - Acceso no autorizado a datos
    - Exposición de datos sensibles
  
  Network_Attacks:
    - Man-in-the-middle
    - Denial of Service (DoS)
    - Interceptación de comunicaciones
  
  Insider_Threats:
    - Abuso de privilegios
    - Acceso no autorizado
    - Fuga de datos intencional
  
  Compliance_Violations:
    - Incumplimiento de GDPR
    - Violaciones de HIPAA
    - Incumplimiento de SOX
```

#### Modelo de Seguridad Zero Trust
```csharp
public class ZeroTrustSecurityModel
{
    private readonly IAuthenticationService _authService;
    private readonly IAuthorizationService _authzService;
    private readonly IEncryptionService _encryptionService;
    private readonly IAuditService _auditService;
    
    public async Task<SecurityResult> ValidateRequestAsync(SecurityRequest request)
    {
        // 1. Verificar identidad (Never Trust, Always Verify)
        var identity = await _authService.VerifyIdentityAsync(request.Credentials);
        if (!identity.IsValid)
        {
            await _auditService.LogSecurityEventAsync(SecurityEventType.AuthenticationFailed, request);
            return SecurityResult.Failed("Invalid identity");
        }
        
        // 2. Verificar autorización
        var authorization = await _authzService.CheckAuthorizationAsync(identity, request.Resource, request.Action);
        if (!authorization.IsAuthorized)
        {
            await _auditService.LogSecurityEventAsync(SecurityEventType.AuthorizationFailed, request);
            return SecurityResult.Failed("Insufficient privileges");
        }
        
        // 3. Verificar contexto de la solicitud
        var contextValidation = await ValidateRequestContextAsync(request, identity);
        if (!contextValidation.IsValid)
        {
            await _auditService.LogSecurityEventAsync(SecurityEventType.ContextValidationFailed, request);
            return SecurityResult.Failed("Invalid request context");
        }
        
        // 4. Registrar acceso exitoso
        await _auditService.LogSecurityEventAsync(SecurityEventType.AccessGranted, request);
        
        return SecurityResult.Success(identity, authorization);
    }
}
```

### 2. Autenticación y Autorización

#### Sistema de Autenticación Multi-Factor
```csharp
public class MultiFactorAuthenticationService : IAuthenticationService
{
    private readonly IUserRepository _userRepository;
    private readonly IPasswordHasher _passwordHasher;
    private readonly ITotpService _totpService;
    private readonly ISmsService _smsService;
    private readonly IEmailService _emailService;
    
    public async Task<AuthenticationResult> AuthenticateAsync(AuthenticationRequest request)
    {
        // 1. Verificar credenciales básicas
        var user = await _userRepository.GetByUsernameAsync(request.Username);
        if (user == null || !_passwordHasher.Verify(request.Password, user.PasswordHash))
        {
            return AuthenticationResult.Failed("Invalid credentials");
        }
        
        // 2. Verificar segundo factor
        var secondFactorResult = await VerifySecondFactorAsync(user, request.SecondFactor);
        if (!secondFactorResult.IsValid)
        {
            return AuthenticationResult.Failed("Invalid second factor");
        }
        
        // 3. Verificar tercer factor si está habilitado
        if (user.RequiresThirdFactor)
        {
            var thirdFactorResult = await VerifyThirdFactorAsync(user, request.ThirdFactor);
            if (!thirdFactorResult.IsValid)
            {
                return AuthenticationResult.Failed("Invalid third factor");
            }
        }
        
        // 4. Generar token de sesión
        var sessionToken = await GenerateSessionTokenAsync(user);
        
        return AuthenticationResult.Success(user, sessionToken);
    }
    
    private async Task<SecondFactorResult> VerifySecondFactorAsync(User user, string secondFactor)
    {
        switch (user.SecondFactorType)
        {
            case SecondFactorType.TOTP:
                return await _totpService.VerifyAsync(user.TotpSecret, secondFactor);
                
            case SecondFactorType.SMS:
                return await _smsService.VerifyAsync(user.PhoneNumber, secondFactor);
                
            case SecondFactorType.Email:
                return await _emailService.VerifyAsync(user.Email, secondFactor);
                
            default:
                return SecondFactorResult.Failed("Unsupported second factor type");
        }
    }
}
```

#### Sistema de Autorización Basado en Roles y Políticas
```csharp
public class PolicyBasedAuthorizationService : IAuthorizationService
{
    private readonly IPolicyRepository _policyRepository;
    private readonly IRoleRepository _roleRepository;
    private readonly IPolicyEngine _policyEngine;
    
    public async Task<AuthorizationResult> CheckAuthorizationAsync(Identity identity, string resource, string action)
    {
        // 1. Obtener roles del usuario
        var userRoles = await _roleRepository.GetUserRolesAsync(identity.UserId);
        
        // 2. Obtener políticas aplicables
        var applicablePolicies = await _policyRepository.GetPoliciesForResourceAsync(resource, userRoles);
        
        // 3. Evaluar políticas
        var evaluationResult = await _policyEngine.EvaluatePoliciesAsync(applicablePolicies, new PolicyContext
        {
            User = identity,
            Resource = resource,
            Action = action,
            Timestamp = DateTime.UtcNow,
            UserAgent = identity.UserAgent,
            IpAddress = identity.IpAddress
        });
        
        return new AuthorizationResult
        {
            IsAuthorized = evaluationResult.IsAllowed,
            Policies = evaluationResult.AppliedPolicies,
            DenialReason = evaluationResult.DenialReason
        };
    }
}

public class PolicyEngine : IPolicyEngine
{
    public async Task<PolicyEvaluationResult> EvaluatePoliciesAsync(List<Policy> policies, PolicyContext context)
    {
        var result = new PolicyEvaluationResult();
        
        foreach (var policy in policies.OrderBy(p => p.Priority))
        {
            var evaluation = await EvaluatePolicyAsync(policy, context);
            
            if (evaluation.IsAllowed == false)
            {
                result.IsAllowed = false;
                result.DenialReason = evaluation.Reason;
                result.AppliedPolicies.Add(policy);
                break; // Política de denegación tiene prioridad
            }
            
            result.AppliedPolicies.Add(policy);
        }
        
        return result;
    }
    
    private async Task<PolicyEvaluation> EvaluatePolicyAsync(Policy policy, PolicyContext context)
    {
        // Evaluar condiciones de la política
        var conditionsMet = await EvaluateConditionsAsync(policy.Conditions, context);
        
        if (!conditionsMet)
        {
            return PolicyEvaluation.Allowed("Conditions not met");
        }
        
        // Evaluar reglas de la política
        var rulesResult = await EvaluateRulesAsync(policy.Rules, context);
        
        return rulesResult;
    }
}
```

### 3. Encriptación de Datos

#### Encriptación en Reposo
```csharp
public class DataEncryptionService : IDataEncryptionService
{
    private readonly IKeyManagementService _keyManagement;
    private readonly IEncryptionProvider _encryptionProvider;
    
    public async Task<EncryptedData> EncryptDataAsync(object data, EncryptionLevel level)
    {
        var encryptionKey = await _keyManagement.GetEncryptionKeyAsync(level);
        
        var serializedData = JsonSerializer.Serialize(data);
        var encryptedBytes = await _encryptionProvider.EncryptAsync(
            Encoding.UTF8.GetBytes(serializedData), 
            encryptionKey);
        
        return new EncryptedData
        {
            EncryptedBytes = encryptedBytes,
            KeyId = encryptionKey.Id,
            Algorithm = encryptionKey.Algorithm,
            Iv = encryptionKey.Iv,
            CreatedAt = DateTime.UtcNow
        };
    }
    
    public async Task<T> DecryptDataAsync<T>(EncryptedData encryptedData)
    {
        var encryptionKey = await _keyManagement.GetEncryptionKeyByIdAsync(encryptedData.KeyId);
        
        var decryptedBytes = await _encryptionProvider.DecryptAsync(
            encryptedData.EncryptedBytes,
            encryptionKey);
        
        var decryptedJson = Encoding.UTF8.GetString(decryptedBytes);
        return JsonSerializer.Deserialize<T>(decryptedJson);
    }
}

public class FieldLevelEncryption
{
    private readonly Dictionary<string, IEncryptionProvider> _fieldEncryptors;
    
    public async Task<Document> EncryptSensitiveFieldsAsync(Document document, List<string> sensitiveFields)
    {
        var encryptedDocument = document.Clone();
        
        foreach (var field in sensitiveFields)
        {
            if (document.ContainsKey(field))
            {
                var encryptedValue = await EncryptFieldValueAsync(document[field]);
                encryptedDocument[field] = encryptedValue;
            }
        }
        
        return encryptedDocument;
    }
    
    private async Task<EncryptedField> EncryptFieldValueAsync(object value)
    {
        var fieldType = value.GetType().Name;
        var encryptor = _fieldEncryptors.GetValueOrDefault(fieldType);
        
        if (encryptor == null)
        {
            throw new InvalidOperationException($"No encryptor found for field type: {fieldType}");
        }
        
        var encryptedBytes = await encryptor.EncryptAsync(value);
        
        return new EncryptedField
        {
            EncryptedValue = encryptedBytes,
            FieldType = fieldType,
            EncryptionTimestamp = DateTime.UtcNow
        };
    }
}
```

#### Encriptación en Tránsito
```csharp
public class TransportSecurityService
{
    private readonly ICertificateManager _certificateManager;
    private readonly ITlsConfiguration _tlsConfig;
    
    public async Task<SecureConnection> EstablishSecureConnectionAsync(string endpoint)
    {
        // 1. Obtener certificado del servidor
        var serverCertificate = await _certificateManager.GetServerCertificateAsync(endpoint);
        
        // 2. Verificar certificado
        var certificateValidation = await ValidateCertificateAsync(serverCertificate);
        if (!certificateValidation.IsValid)
        {
            throw new SecurityException($"Invalid certificate: {certificateValidation.Error}");
        }
        
        // 3. Establecer conexión TLS
        var tlsConnection = await _tlsConfig.EstablishConnectionAsync(endpoint, serverCertificate);
        
        // 4. Verificar suite de cifrado
        var cipherSuite = tlsConnection.NegotiatedCipherSuite;
        if (!IsCipherSuiteSecure(cipherSuite))
        {
            throw new SecurityException($"Insecure cipher suite: {cipherSuite}");
        }
        
        return new SecureConnection
        {
            Endpoint = endpoint,
            Certificate = serverCertificate,
            CipherSuite = cipherSuite,
            ConnectionId = tlsConnection.ConnectionId
        };
    }
    
    private bool IsCipherSuiteSecure(string cipherSuite)
    {
        var secureSuites = new[]
        {
            "TLS_AES_256_GCM_SHA384",
            "TLS_CHACHA20_POLY1305_SHA256",
            "TLS_AES_128_GCM_SHA256"
        };
        
        return secureSuites.Contains(cipherSuite);
    }
}
```

### 4. Auditoría y Logging

#### Sistema de Auditoría Comprehensivo
```csharp
public class ComprehensiveAuditService : IAuditService
{
    private readonly IAuditRepository _auditRepository;
    private readonly IAuditFormatter _formatter;
    private readonly IAuditStorage _storage;
    
    public async Task LogSecurityEventAsync(SecurityEventType eventType, SecurityRequest request)
    {
        var auditEvent = new SecurityAuditEvent
        {
            Id = Guid.NewGuid(),
            EventType = eventType,
            Timestamp = DateTime.UtcNow,
            UserId = request.UserId,
            Username = request.Username,
            IpAddress = request.IpAddress,
            UserAgent = request.UserAgent,
            Resource = request.Resource,
            Action = request.Action,
            Success = eventType == SecurityEventType.AccessGranted,
            Metadata = await CollectEventMetadataAsync(request)
        };
        
        // Almacenar en múltiples ubicaciones para redundancia
        await Task.WhenAll(
            _auditRepository.StoreAsync(auditEvent),
            _storage.StoreAsync(auditEvent),
            LogToExternalSystemAsync(auditEvent)
        );
    }
    
    public async Task LogDataAccessEventAsync(DataAccessEvent accessEvent)
    {
        var auditEvent = new DataAccessAuditEvent
        {
            Id = Guid.NewGuid(),
            Timestamp = DateTime.UtcNow,
            UserId = accessEvent.UserId,
            Database = accessEvent.Database,
            Collection = accessEvent.Collection,
            Operation = accessEvent.Operation,
            DocumentId = accessEvent.DocumentId,
            FieldsAccessed = accessEvent.FieldsAccessed,
            DataBefore = await SanitizeDataForAuditAsync(accessEvent.DataBefore),
            DataAfter = await SanitizeDataForAuditAsync(accessEvent.DataAfter),
            Query = accessEvent.Query,
            ExecutionTime = accessEvent.ExecutionTime
        };
        
        await _auditRepository.StoreAsync(auditEvent);
    }
    
    private async Task<Dictionary<string, object>> CollectEventMetadataAsync(SecurityRequest request)
    {
        var metadata = new Dictionary<string, object>
        {
            ["SessionId"] = request.SessionId,
            ["RequestId"] = request.RequestId,
            ["CorrelationId"] = request.CorrelationId,
            ["Geolocation"] = await GetGeolocationAsync(request.IpAddress),
            ["RiskScore"] = await CalculateRiskScoreAsync(request),
            ["DeviceFingerprint"] = await GenerateDeviceFingerprintAsync(request),
            ["PreviousEvents"] = await GetRecentEventsAsync(request.UserId, TimeSpan.FromMinutes(5))
        };
        
        return metadata;
    }
}
```

#### Logging Estructurado
```csharp
public class StructuredLoggingService
{
    private readonly ILogger _logger;
    private readonly ILogFormatter _formatter;
    
    public async Task LogDatabaseOperationAsync(DatabaseOperation operation)
    {
        var logEntry = new StructuredLogEntry
        {
            Timestamp = DateTime.UtcNow,
            Level = LogLevel.Information,
            Category = "Database",
            Operation = operation.Type,
            Database = operation.Database,
            Collection = operation.Collection,
            UserId = operation.UserId,
            Duration = operation.Duration,
            Success = operation.Success,
            ErrorMessage = operation.ErrorMessage,
            Metadata = new Dictionary<string, object>
            {
                ["Query"] = operation.Query,
                ["Parameters"] = operation.Parameters,
                ["AffectedRows"] = operation.AffectedRows,
                ["ConnectionId"] = operation.ConnectionId
            }
        };
        
        var formattedLog = await _formatter.FormatAsync(logEntry);
        await _logger.LogAsync(formattedLog);
    }
    
    public async Task LogSecurityViolationAsync(SecurityViolation violation)
    {
        var logEntry = new StructuredLogEntry
        {
            Timestamp = DateTime.UtcNow,
            Level = LogLevel.Warning,
            Category = "Security",
            Operation = "SecurityViolation",
            UserId = violation.UserId,
            IpAddress = violation.IpAddress,
            Resource = violation.Resource,
            Action = violation.Action,
            ViolationType = violation.Type,
            RiskScore = violation.RiskScore,
            Metadata = new Dictionary<string, object>
            {
                ["PreviousViolations"] = violation.PreviousViolations,
                ["Geolocation"] = violation.Geolocation,
                ["UserAgent"] = violation.UserAgent,
                ["SessionData"] = violation.SessionData
            }
        };
        
        var formattedLog = await _formatter.FormatAsync(logEntry);
        await _logger.LogAsync(formattedLog);
        
        // Enviar alerta de seguridad
        await SendSecurityAlertAsync(violation);
    }
}
```

### 5. Compliance y Regulaciones

#### Implementación de GDPR
```csharp
public class GDPRComplianceService
{
    private readonly IDataRepository _dataRepository;
    private readonly IConsentManager _consentManager;
    private readonly IDataAnonymizer _anonymizer;
    
    public async Task<GDPRResponse> ProcessDataSubjectRequestAsync(DataSubjectRequest request)
    {
        switch (request.RequestType)
        {
            case DataSubjectRequestType.Access:
                return await ProcessAccessRequestAsync(request);
                
            case DataSubjectRequestType.Rectification:
                return await ProcessRectificationRequestAsync(request);
                
            case DataSubjectRequestType.Erasure:
                return await ProcessErasureRequestAsync(request);
                
            case DataSubjectRequestType.Portability:
                return await ProcessPortabilityRequestAsync(request);
                
            default:
                throw new ArgumentException($"Unsupported request type: {request.RequestType}");
        }
    }
    
    private async Task<GDPRResponse> ProcessAccessRequestAsync(DataSubjectRequest request)
    {
        // Verificar consentimiento
        var consent = await _consentManager.GetConsentAsync(request.DataSubjectId);
        if (!consent.HasValidConsent)
        {
            return GDPRResponse.Denied("No valid consent found");
        }
        
        // Recopilar todos los datos del sujeto
        var personalData = await _dataRepository.GetPersonalDataAsync(request.DataSubjectId);
        
        // Filtrar datos según el consentimiento
        var filteredData = await FilterDataByConsentAsync(personalData, consent);
        
        // Formatear respuesta
        var response = new GDPRResponse
        {
            RequestId = request.Id,
            DataSubjectId = request.DataSubjectId,
            RequestType = request.RequestType,
            Status = "Completed",
            Data = filteredData,
            ProcessedAt = DateTime.UtcNow
        };
        
        // Registrar la solicitud
        await LogDataSubjectRequestAsync(request, response);
        
        return response;
    }
    
    private async Task<GDPRResponse> ProcessErasureRequestAsync(DataSubjectRequest request)
    {
        // Verificar si la eliminación es legalmente permitida
        var erasureValidation = await ValidateErasureRequestAsync(request);
        if (!erasureValidation.IsAllowed)
        {
            return GDPRResponse.Denied(erasureValidation.Reason);
        }
        
        // Anonimizar datos en lugar de eliminarlos completamente
        var anonymizedData = await _anonymizer.AnonymizePersonalDataAsync(request.DataSubjectId);
        
        // Actualizar registros con datos anonimizados
        await _dataRepository.UpdatePersonalDataAsync(request.DataSubjectId, anonymizedData);
        
        // Marcar como eliminado para el sujeto
        await _dataRepository.MarkAsDeletedAsync(request.DataSubjectId);
        
        return new GDPRResponse
        {
            RequestId = request.Id,
            DataSubjectId = request.DataSubjectId,
            RequestType = request.RequestType,
            Status = "Completed",
            ProcessedAt = DateTime.UtcNow
        };
    }
}
```

#### Implementación de HIPAA
```csharp
public class HIPAAComplianceService
{
    private readonly IDataRepository _dataRepository;
    private readonly IAccessControlService _accessControl;
    private readonly IAuditService _auditService;
    
    public async Task<HIPAAValidationResult> ValidateHIPAAComplianceAsync(string userId, string resource)
    {
        var validationResult = new HIPAAValidationResult();
        
        // 1. Verificar autorización mínima necesaria
        var authorization = await _accessControl.CheckAuthorizationAsync(userId, resource, "READ");
        if (!authorization.IsAuthorized)
        {
            validationResult.AddViolation("Insufficient authorization");
        }
        
        // 2. Verificar propósito de acceso
        var accessPurpose = await GetAccessPurposeAsync(userId, resource);
        if (!IsValidHIPAAPurpose(accessPurpose))
        {
            validationResult.AddViolation("Invalid access purpose");
        }
        
        // 3. Verificar logging de acceso
        var accessLogging = await VerifyAccessLoggingAsync(userId, resource);
        if (!accessLogging.IsCompliant)
        {
            validationResult.AddViolation("Insufficient access logging");
        }
        
        // 4. Verificar encriptación de datos
        var encryptionStatus = await VerifyDataEncryptionAsync(resource);
        if (!encryptionStatus.IsEncrypted)
        {
            validationResult.AddViolation("Data not properly encrypted");
        }
        
        return validationResult;
    }
    
    private bool IsValidHIPAAPurpose(string purpose)
    {
        var validPurposes = new[]
        {
            "Treatment",
            "Payment",
            "Healthcare Operations",
            "Research",
            "Public Health",
            "Required by Law"
        };
        
        return validPurposes.Contains(purpose);
    }
    
    public async Task LogPHIAccessAsync(string userId, string resource, string purpose)
    {
        var accessLog = new PHIAccessLog
        {
            Id = Guid.NewGuid(),
            Timestamp = DateTime.UtcNow,
            UserId = userId,
            Resource = resource,
            Purpose = purpose,
            IpAddress = await GetUserIpAddressAsync(userId),
            SessionId = await GetUserSessionIdAsync(userId)
        };
        
        await _auditService.LogPHIAccessAsync(accessLog);
    }
}
```

### 6. Gestión de Claves y Certificados

#### Key Management Service
```csharp
public class KeyManagementService : IKeyManagementService
{
    private readonly IKeyStore _keyStore;
    private readonly IKeyRotationService _rotationService;
    private readonly IKeyBackupService _backupService;
    
    public async Task<EncryptionKey> GetEncryptionKeyAsync(EncryptionLevel level)
    {
        var keyId = await GetActiveKeyIdAsync(level);
        var key = await _keyStore.GetKeyAsync(keyId);
        
        if (key == null || key.IsExpired)
        {
            // Rotar clave si es necesario
            key = await _rotationService.RotateKeyAsync(level);
        }
        
        return key;
    }
    
    public async Task<EncryptionKey> RotateKeyAsync(EncryptionLevel level)
    {
        // 1. Generar nueva clave
        var newKey = await GenerateNewKeyAsync(level);
        
        // 2. Re-encriptar datos existentes
        await ReEncryptDataWithNewKeyAsync(level, newKey);
        
        // 3. Marcar nueva clave como activa
        await ActivateNewKeyAsync(level, newKey);
        
        // 4. Hacer backup de la nueva clave
        await _backupService.BackupKeyAsync(newKey);
        
        // 5. Programar próxima rotación
        await ScheduleNextRotationAsync(level);
        
        return newKey;
    }
    
    private async Task ReEncryptDataWithNewKeyAsync(EncryptionLevel level, EncryptionKey newKey)
    {
        var oldKey = await GetActiveKeyIdAsync(level);
        var dataToReEncrypt = await GetDataEncryptedWithKeyAsync(oldKey);
        
        foreach (var data in dataToReEncrypt)
        {
            // Desencriptar con clave antigua
            var decryptedData = await DecryptDataAsync(data, oldKey);
            
            // Encriptar con nueva clave
            var reEncryptedData = await EncryptDataAsync(decryptedData, newKey);
            
            // Actualizar en la base de datos
            await UpdateEncryptedDataAsync(data.Id, reEncryptedData);
        }
    }
}
```

#### Certificate Management
```csharp
public class CertificateManager : ICertificateManager
{
    private readonly ICertificateStore _certificateStore;
    private readonly ICertificateValidator _validator;
    private readonly ICertificateRenewalService _renewalService;
    
    public async Task<X509Certificate2> GetServerCertificateAsync(string endpoint)
    {
        var certificate = await _certificateStore.GetCertificateAsync(endpoint);
        
        if (certificate == null)
        {
            throw new SecurityException($"No certificate found for endpoint: {endpoint}");
        }
        
        // Verificar si el certificado está próximo a expirar
        if (IsCertificateExpiringSoon(certificate))
        {
            await _renewalService.RenewCertificateAsync(endpoint);
            certificate = await _certificateStore.GetCertificateAsync(endpoint);
        }
        
        return certificate;
    }
    
    private bool IsCertificateExpiringSoon(X509Certificate2 certificate)
    {
        var expirationDate = certificate.NotAfter;
        var warningThreshold = TimeSpan.FromDays(30);
        
        return DateTime.UtcNow.Add(warningThreshold) > expirationDate;
    }
    
    public async Task<bool> ValidateCertificateAsync(X509Certificate2 certificate)
    {
        // 1. Verificar fecha de validez
        if (DateTime.UtcNow < certificate.NotBefore || DateTime.UtcNow > certificate.NotAfter)
        {
            return false;
        }
        
        // 2. Verificar cadena de certificados
        var chainValidation = await _validator.ValidateChainAsync(certificate);
        if (!chainValidation.IsValid)
        {
            return false;
        }
        
        // 3. Verificar revocación
        var revocationStatus = await _validator.CheckRevocationStatusAsync(certificate);
        if (revocationStatus.IsRevoked)
        {
            return false;
        }
        
        // 4. Verificar uso de clave
        var keyUsageValidation = await _validator.ValidateKeyUsageAsync(certificate);
        if (!keyUsageValidation.IsValid)
        {
            return false;
        }
        
        return true;
    }
}
```

### 7. Detección de Intrusiones

#### Intrusion Detection System
```csharp
public class IntrusionDetectionService
{
    private readonly IBehaviorAnalyzer _behaviorAnalyzer;
    private readonly IThreatIntelligenceService _threatIntelligence;
    private readonly IAlertService _alertService;
    
    public async Task<ThreatAssessment> AssessThreatAsync(SecurityEvent securityEvent)
    {
        var assessment = new ThreatAssessment();
        
        // 1. Análisis de comportamiento
        var behaviorAnalysis = await _behaviorAnalyzer.AnalyzeBehaviorAsync(securityEvent);
        assessment.BehaviorScore = behaviorAnalysis.RiskScore;
        
        // 2. Verificación contra amenazas conocidas
        var threatIntelligence = await _threatIntelligence.CheckThreatAsync(securityEvent);
        assessment.ThreatIntelligenceScore = threatIntelligence.RiskScore;
        
        // 3. Análisis de patrones
        var patternAnalysis = await AnalyzePatternsAsync(securityEvent);
        assessment.PatternScore = patternAnalysis.RiskScore;
        
        // 4. Calcular score total
        assessment.TotalRiskScore = CalculateTotalRiskScore(assessment);
        
        // 5. Determinar nivel de amenaza
        assessment.ThreatLevel = DetermineThreatLevel(assessment.TotalRiskScore);
        
        // 6. Generar alertas si es necesario
        if (assessment.ThreatLevel >= ThreatLevel.High)
        {
            await _alertService.SendThreatAlertAsync(assessment);
        }
        
        return assessment;
    }
    
    private async Task<PatternAnalysis> AnalyzePatternsAsync(SecurityEvent securityEvent)
    {
        var patterns = new List<SecurityPattern>();
        
        // Patrón de acceso fuera de horario
        if (IsAccessOutsideBusinessHours(securityEvent.Timestamp))
        {
            patterns.Add(new SecurityPattern
            {
                Type = PatternType.AccessOutsideBusinessHours,
                RiskScore = 0.3
            });
        }
        
        // Patrón de múltiples intentos fallidos
        var failedAttempts = await GetRecentFailedAttemptsAsync(securityEvent.UserId);
        if (failedAttempts.Count > 5)
        {
            patterns.Add(new SecurityPattern
            {
                Type = PatternType.MultipleFailedAttempts,
                RiskScore = 0.5
            });
        }
        
        // Patrón de acceso desde ubicación inusual
        var unusualLocation = await DetectUnusualLocationAsync(securityEvent.IpAddress, securityEvent.UserId);
        if (unusualLocation)
        {
            patterns.Add(new SecurityPattern
            {
                Type = PatternType.UnusualLocation,
                RiskScore = 0.4
            });
        }
        
        return new PatternAnalysis
        {
            Patterns = patterns,
            RiskScore = patterns.Sum(p => p.RiskScore)
        };
    }
}
```

### 8. Implementación Práctica

#### Configuration de Seguridad
```json
{
  "Security": {
    "Authentication": {
      "MultiFactor": {
        "Enabled": true,
        "Required": true,
        "Types": ["TOTP", "SMS", "Email"]
      },
      "Session": {
        "Timeout": "00:30:00",
        "MaxConcurrentSessions": 3,
        "RequireReauthentication": true
      }
    },
    "Encryption": {
      "AtRest": {
        "Enabled": true,
        "Algorithm": "AES-256-GCM",
        "KeyRotationDays": 90
      },
      "InTransit": {
        "Enabled": true,
        "TLSVersion": "1.3",
        "CipherSuites": ["TLS_AES_256_GCM_SHA384"]
      }
    },
    "Audit": {
      "Enabled": true,
      "RetentionDays": 2555,
      "Storage": ["Database", "File", "External"]
    },
    "Compliance": {
      "GDPR": {
        "Enabled": true,
        "DataRetentionDays": 2555,
        "RightToErasure": true
      },
      "HIPAA": {
        "Enabled": true,
        "PHIAccessLogging": true,
        "EncryptionRequired": true
      }
    }
  }
}
```

#### Dependency Injection
```csharp
// Program.cs
builder.Services.AddSingleton<IAuthenticationService, MultiFactorAuthenticationService>();
builder.Services.AddSingleton<IAuthorizationService, PolicyBasedAuthorizationService>();
builder.Services.AddSingleton<IDataEncryptionService, DataEncryptionService>();
builder.Services.AddSingleton<IAuditService, ComprehensiveAuditService>();
builder.Services.AddSingleton<IGDPRComplianceService, GDPRComplianceService>();
builder.Services.AddSingleton<IHIPAAComplianceService, HIPAAComplianceService>();
builder.Services.AddSingleton<IKeyManagementService, KeyManagementService>();
builder.Services.AddSingleton<ICertificateManager, CertificateManager>();
builder.Services.AddSingleton<IIntrusionDetectionService, IntrusionDetectionService>();
```

### 9. Testing de Seguridad

#### Security Testing
```csharp
[TestFixture]
public class SecurityTests
{
    [Test]
    public async Task Authentication_ShouldRequireMultiFactor()
    {
        // Arrange
        var authService = new MultiFactorAuthenticationService();
        var request = new AuthenticationRequest
        {
            Username = "testuser",
            Password = "password123",
            SecondFactor = "123456"
        };
        
        // Act
        var result = await authService.AuthenticateAsync(request);
        
        // Assert
        Assert.That(result.IsSuccess, Is.False);
        Assert.That(result.ErrorMessage, Contains.Substring("second factor"));
    }
    
    [Test]
    public async Task Authorization_ShouldEnforceLeastPrivilege()
    {
        // Arrange
        var authzService = new PolicyBasedAuthorizationService();
        var identity = new Identity { UserId = "user1", Roles = new[] { "User" } };
        
        // Act
        var result = await authzService.CheckAuthorizationAsync(identity, "admin:users", "DELETE");
        
        // Assert
        Assert.That(result.IsAuthorized, Is.False);
    }
    
    [Test]
    public async Task Encryption_ShouldProtectSensitiveData()
    {
        // Arrange
        var encryptionService = new DataEncryptionService();
        var sensitiveData = new { SSN = "123-45-6789", CreditCard = "4111-1111-1111-1111" };
        
        // Act
        var encryptedData = await encryptionService.EncryptDataAsync(sensitiveData, EncryptionLevel.High);
        var decryptedData = await encryptionService.DecryptDataAsync<object>(encryptedData);
        
        // Assert
        Assert.That(encryptedData.EncryptedBytes, Is.Not.Null);
        Assert.That(JsonSerializer.Serialize(decryptedData), Is.EqualTo(JsonSerializer.Serialize(sensitiveData)));
    }
}
```

### 10. Monitoreo de Seguridad

#### Security Monitoring Dashboard
```csharp
public class SecurityMonitoringDashboard
{
    private readonly ISecurityMetricsCollector _metricsCollector;
    private readonly IThreatIntelligenceService _threatIntelligence;
    
    public async Task<SecurityDashboard> GetSecurityOverviewAsync()
    {
        var dashboard = new SecurityDashboard();
        
        // Métricas de autenticación
        dashboard.AuthenticationMetrics = await _metricsCollector.GetAuthenticationMetricsAsync();
        
        // Métricas de autorización
        dashboard.AuthorizationMetrics = await _metricsCollector.GetAuthorizationMetricsAsync();
        
        // Métricas de amenazas
        dashboard.ThreatMetrics = await _threatIntelligence.GetThreatMetricsAsync();
        
        // Métricas de compliance
        dashboard.ComplianceMetrics = await _metricsCollector.GetComplianceMetricsAsync();
        
        // Alertas activas
        dashboard.ActiveAlerts = await GetActiveSecurityAlertsAsync();
        
        return dashboard;
    }
    
    private async Task<List<SecurityAlert>> GetActiveSecurityAlertsAsync()
    {
        var alerts = new List<SecurityAlert>();
        
        // Alertas de alta prioridad
        var highPriorityAlerts = await GetHighPriorityAlertsAsync();
        alerts.AddRange(highPriorityAlerts);
        
        // Alertas de compliance
        var complianceAlerts = await GetComplianceAlertsAsync();
        alerts.AddRange(complianceAlerts);
        
        // Alertas de amenazas
        var threatAlerts = await GetThreatAlertsAsync();
        alerts.AddRange(threatAlerts);
        
        return alerts.OrderByDescending(a => a.Priority).ToList();
    }
}
```

## Ejercicios Prácticos

### Ejercicio 1: Implementación de MFA
Implementa un sistema de autenticación multi-factor completo.

### Ejercicio 2: Sistema de Autorización
Construye un sistema de autorización basado en políticas y roles.

### Ejercicio 3: Encriptación de Datos
Implementa encriptación en reposo y en tránsito para datos sensibles.

### Ejercicio 4: Sistema de Auditoría
Crea un sistema de auditoría comprehensivo con logging estructurado.

### Ejercicio 5: Compliance GDPR
Implementa funcionalidades de compliance con GDPR.

### Ejercicio 6: Compliance HIPAA
Implementa funcionalidades de compliance con HIPAA.

### Ejercicio 7: Gestión de Claves
Construye un sistema de gestión de claves con rotación automática.

### Ejercicio 8: Detección de Intrusiones
Implementa un sistema de detección de intrusiones basado en comportamiento.

### Ejercicio 9: Testing de Seguridad
Crea tests comprehensivos para validar la seguridad del sistema.

### Ejercicio 10: Monitoreo de Seguridad
Implementa un dashboard de monitoreo de seguridad en tiempo real.

## Proyecto del Módulo

### Sistema de Seguridad Empresarial
Construye un sistema de seguridad completo que incluya:
- Autenticación multi-factor
- Autorización basada en políticas
- Encriptación de datos
- Auditoría comprehensiva
- Compliance con regulaciones
- Detección de intrusiones
- Monitoreo en tiempo real

## Evaluación

### Criterios de Evaluación
- Implementación correcta de autenticación y autorización
- Encriptación efectiva de datos sensibles
- Sistema de auditoría comprehensivo
- Compliance con regulaciones aplicables
- Gestión segura de claves y certificados
- Detección efectiva de amenazas
- Tests de seguridad válidos

### Preguntas de Evaluación
1. ¿Cómo implementarías un sistema de seguridad Zero Trust en un entorno NoSQL distribuido?
2. ¿Qué estrategias usarías para proteger datos sensibles en múltiples bases de datos?
3. ¿Cómo asegurarías el compliance con GDPR en un sistema de persistencia políglota?
4. ¿Qué técnicas implementarías para detectar intrusiones en tiempo real?

## Recursos Adicionales

### Documentación Oficial
- [OWASP NoSQL Injection](https://owasp.org/www-community/attacks/NoSQL_Injection)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [GDPR Guidelines](https://gdpr.eu/)
- [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html)

### Herramientas
- OWASP ZAP para testing de seguridad
- HashiCorp Vault para gestión de secretos
- ELK Stack para logging y análisis

### Próximos Pasos
En el siguiente módulo aprenderás sobre Machine Learning y análisis avanzado en sistemas NoSQL.
