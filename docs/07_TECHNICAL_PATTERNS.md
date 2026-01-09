# Technical Patterns and Best Practices

## Overview

This document outlines the key technical patterns, coding standards, and best practices used throughout the Marine Insurance CRM system, providing guidance for development, maintenance, and extension.

## Core Development Patterns

### 1. Plugin Architecture Pattern

#### Standard Plugin Structure
```csharp
public class StandardPlugin : IPlugin
{
    private ITracingService tracingService;
    private IOrganizationService service;
    
    public void Execute(IServiceProvider serviceProvider)
    {
        // Initialize services
        tracingService = (ITracingService)serviceProvider.GetService(typeof(ITracingService));
        var context = (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));
        var serviceFactory = (IOrganizationServiceFactory)serviceProvider.GetService(typeof(IOrganizationServiceFactory));
        service = serviceFactory.CreateOrganizationService(context.UserId);
        
        // Depth control to prevent infinite recursion
        if (context.Depth > 1)
        {
            tracingService.Trace("Plugin exited due to recursion!");
            return;
        }
        
        try
        {
            // Message validation
            if (context.MessageName != "Create" && context.MessageName != "Update")
            {
                return;
            }
            
            // Target entity validation
            if (context.InputParameters.Contains("Target") && 
                context.InputParameters["Target"] is Entity targetEntity)
            {
                ProcessEntity(targetEntity);
            }
        }
        catch (FaultException<OrganizationServiceFault> ex)
        {
            throw new InvalidPluginExecutionException($"An error occurred: {ex.Message}", ex);
        }
    }
    
    private void ProcessEntity(Entity entity)
    {
        // Business logic implementation
    }
}
```

#### Plugin Registration Best Practices
```csharp
// Plugin registration attributes (conceptual)
[PluginRegistration(
    MessageName = "Create",
    EntityLogicalName = "salesorder",
    Stage = PluginStage.PostOperation,
    ExecutionMode = PluginExecutionMode.Synchronous,
    FilteringAttributes = "new_avenantaucontrat,new_typedavenant")]
public class AvenantCreationPlugin : IPlugin
{
    // Implementation
}
```

### 2. Common Methods Pattern

#### Utility Class Structure
```csharp
public static class CommonMethods
{
    public static bool IsAttributeExists(Entity entity, string attributeName)
    {
        return entity.Attributes.Contains(attributeName);
    }
    
    public static bool IsAttributeHasValue(Entity entity, string attributeName)
    {
        return entity.Attributes.Contains(attributeName) && 
               entity.Attributes[attributeName] != null;
    }
    
    public static T GetFieldValue<T>(Entity entity, string fieldName)
    {
        if (IsAttributeHasValue(entity, fieldName))
        {
            var value = entity.Attributes[fieldName];
            
            return value switch
            {
                T directValue => directValue,
                OptionSetValue osv when typeof(T) == typeof(int) => (T)(object)osv.Value,
                Money money when typeof(T) == typeof(decimal) => (T)(object)money.Value,
                EntityReference er when typeof(T) == typeof(EntityReference) => (T)(object)er,
                AliasedValue av => GetFieldValue<T>(new Entity { [fieldName] = av.Value }, fieldName),
                _ => default(T)
            };
        }
        
        return default(T);
    }
    
    public static void Trace(ITracingService tracingService, string message)
    {
        tracingService?.Trace($"[{DateTime.UtcNow:yyyy-MM-dd HH:mm:ss}] {message}");
    }
    
    public static T GetAggregateValue<T>(Entity entity, string aliasName)
    {
        if (entity.Contains(aliasName) && entity[aliasName] is AliasedValue aliasedValue)
        {
            return (T)aliasedValue.Value;
        }
        return default(T);
    }
}
```

### 3. Data Copying Pattern

#### Entity Data Copying
```csharp
public class DataCopyingPattern
{
    public void CopyEntityData(Entity source, Entity target, string[] fieldsToCopy)
    {
        foreach (var fieldName in fieldsToCopy)
        {
            if (CommonMethods.IsAttributeHasValue(source, fieldName))
            {
                target[fieldName] = source[fieldName];
            }
        }
    }
    
    public void CopyRelatedEntities(Guid sourceId, Guid targetId, string sourceEntityName, 
                                   string targetEntityName, string relationshipName)
    {
        var relatedEntities = GetRelatedEntities(sourceId, sourceEntityName, relationshipName);
        
        foreach (var relatedEntity in relatedEntities.Entities)
        {
            var newEntity = CloneEntity(relatedEntity);
            newEntity.Id = Guid.Empty;
            newEntity[GetLookupFieldName(targetEntityName)] = new EntityReference(targetEntityName, targetId);
            
            service.Create(newEntity);
        }
    }
    
    private Entity CloneEntity(Entity source)
    {
        var clone = new Entity(source.LogicalName);
        
        foreach (var attribute in source.Attributes)
        {
            if (!IsSystemField(attribute.Key))
            {
                clone[attribute.Key] = attribute.Value;
            }
        }
        
        return clone;
    }
    
    private bool IsSystemField(string fieldName)
    {
        var systemFields = new[] { "createdon", "createdby", "modifiedon", "modifiedby", "versionnumber" };
        return systemFields.Contains(fieldName.ToLower()) || fieldName.EndsWith("id");
    }
}
```

### 4. Relationship Management Pattern

#### Many-to-Many Relationship Handling
```csharp
public class RelationshipManager
{
    public void AssociateEntities(string primaryEntityName, Guid primaryEntityId,
                                 string relationshipName, EntityReferenceCollection relatedEntities)
    {
        if (relatedEntities.Count > 0)
        {
            var relationship = new Relationship(relationshipName);
            service.Associate(primaryEntityName, primaryEntityId, relationship, relatedEntities);
        }
    }
    
    public void DisassociateExistingRelationships(string entityName, Guid entityId, string relationshipName)
    {
        var existingRelationships = GetExistingRelationships(entityName, entityId, relationshipName);
        
        if (existingRelationships.Count > 0)
        {
            var relationship = new Relationship(relationshipName);
            service.Disassociate(entityName, entityId, relationship, existingRelationships);
        }
    }
    
    public void ReplaceRelationships(string entityName, Guid entityId, string relationshipName,
                                   EntityReferenceCollection newRelationships)
    {
        // Remove existing relationships
        DisassociateExistingRelationships(entityName, entityId, relationshipName);
        
        // Add new relationships
        AssociateEntities(entityName, entityId, relationshipName, newRelationships);
    }
    
    private EntityReferenceCollection GetExistingRelationships(string entityName, Guid entityId, 
                                                              string relationshipName)
    {
        // Implementation to retrieve existing relationships
        var query = new QueryExpression(entityName)
        {
            ColumnSet = new ColumnSet(false),
            Criteria = new FilterExpression
            {
                Conditions = { new ConditionExpression($"{entityName}id", ConditionOperator.Equal, entityId) }
            },
            LinkEntities = 
            {
                new LinkEntity
                {
                    LinkFromEntityName = entityName,
                    LinkToEntityName = GetRelatedEntityName(relationshipName),
                    JoinOperator = JoinOperator.Inner,
                    Columns = new ColumnSet(true)
                }
            }
        };
        
        var results = service.RetrieveMultiple(query);
        var entityReferences = new EntityReferenceCollection();
        
        foreach (var entity in results.Entities)
        {
            entityReferences.Add(entity.ToEntityReference());
        }
        
        return entityReferences;
    }
}
```

### 5. Financial Calculation Pattern

#### Multi-Currency Financial Processing
```csharp
public class FinancialCalculationPattern
{
    public class FinancialCalculator
    {
        public decimal CalculatePremium(Entity policy)
        {
            var basePremium = CommonMethods.GetFieldValue<Money>(policy, "base_premium")?.Value ?? 0;
            var taxes = CalculateTaxes(policy);
            var fees = CalculateFees(policy);
            var discounts = CalculateDiscounts(policy);
            
            return basePremium + taxes + fees - discounts;
        }
        
        public decimal CalculateTaxes(Entity policy)
        {
            var basePremium = CommonMethods.GetFieldValue<Money>(policy, "base_premium")?.Value ?? 0;
            var taxRate = GetTaxRate(policy);
            
            return basePremium * (taxRate / 100);
        }
        
        public decimal ConvertCurrency(decimal amount, string fromCurrency, string toCurrency, int agencyType)
        {
            if (fromCurrency == toCurrency)
                return amount;
            
            var exchangeRate = GetExchangeRate(fromCurrency, toCurrency);
            
            return agencyType switch
            {
                1 => amount / exchangeRate,  // Monaco (EUR base)
                2 => amount * exchangeRate,  // Dubai (AED base)
                _ => amount
            };
        }
        
        public void ProcessPaymentFractionation(Entity fractionnement)
        {
            var totalAmount = GetTotalAmount(fractionnement);
            var paymentFrequency = CommonMethods.GetFieldValue<int>(fractionnement, "new_rcurrencepaiement");
            var effectiveDate = CommonMethods.GetFieldValue<DateTime>(fractionnement, "new_datedeffet");
            
            var paymentAmount = totalAmount / paymentFrequency;
            var paymentSchedule = GeneratePaymentSchedule(effectiveDate, paymentFrequency, paymentAmount);
            
            CreatePaymentRecords(fractionnement, paymentSchedule);
        }
        
        private List<PaymentScheduleItem> GeneratePaymentSchedule(DateTime startDate, int frequency, decimal amount)
        {
            var schedule = new List<PaymentScheduleItem>();
            var monthsInterval = 12 / frequency;
            
            for (int i = 0; i < frequency; i++)
            {
                var paymentDate = startDate.AddMonths(i * monthsInterval);
                schedule.Add(new PaymentScheduleItem
                {
                    PaymentDate = paymentDate,
                    Amount = amount,
                    SequenceNumber = i + 1
                });
            }
            
            return schedule;
        }
    }
    
    public class PaymentScheduleItem
    {
        public DateTime PaymentDate { get; set; }
        public decimal Amount { get; set; }
        public int SequenceNumber { get; set; }
    }
}
```

### 6. Document Template Pattern

#### Template Population Framework
```csharp
public class DocumentTemplatePattern
{
    public class TemplatePopulator
    {
        private readonly IOrganizationService service;
        private readonly ITracingService tracingService;
        
        public void PopulateTemplate(Entity sourceEntity, string templateType)
        {
            var templateData = ExtractTemplateData(sourceEntity);
            var formattedData = FormatTemplateData(templateData);
            var templateEntity = CreateTemplateEntity(templateType, formattedData);
            
            service.Create(templateEntity);
        }
        
        private TemplateData ExtractTemplateData(Entity sourceEntity)
        {
            return new TemplateData
            {
                OrderData = ExtractOrderData(sourceEntity),
                ClientData = ExtractClientData(sourceEntity),
                BoatData = ExtractBoatData(sourceEntity),
                FinancialData = ExtractFinancialData(sourceEntity),
                GuaranteeData = ExtractGuaranteeData(sourceEntity)
            };
        }
        
        private FormattedTemplateData FormatTemplateData(TemplateData data)
        {
            var currency = GetCurrency(data.OrderData);
            
            return new FormattedTemplateData
            {
                FormattedAmounts = FormatAmounts(data.FinancialData, currency),
                FormattedDates = FormatDates(data.OrderData),
                FormattedBoatInfo = FormatBoatInformation(data.BoatData),
                FormattedGuarantees = FormatGuarantees(data.GuaranteeData)
            };
        }
        
        private Dictionary<string, string> FormatAmounts(FinancialData financial, CurrencyInfo currency)
        {
            return new Dictionary<string, string>
            {
                ["TotalAmount"] = $"{financial.TotalAmount:N2} {currency.Symbol}",
                ["PremiumAmount"] = $"{financial.PremiumAmount:N2} {currency.Symbol}",
                ["TaxAmount"] = $"{financial.TaxAmount:N2} {currency.Symbol}",
                ["NetAmount"] = $"{financial.NetAmount:N2} {currency.Symbol}"
            };
        }
        
        private Entity CreateTemplateEntity(string templateType, FormattedTemplateData data)
        {
            var templateEntity = new Entity(GetTemplateEntityName(templateType));
            
            // Populate template fields based on type
            switch (templateType.ToLower())
            {
                case "invoice":
                    PopulateInvoiceTemplate(templateEntity, data);
                    break;
                case "policy":
                    PopulatePolicyTemplate(templateEntity, data);
                    break;
                case "certificate":
                    PopulateCertificateTemplate(templateEntity, data);
                    break;
            }
            
            return templateEntity;
        }
    }
    
    public class TemplateData
    {
        public OrderData OrderData { get; set; }
        public ClientData ClientData { get; set; }
        public BoatData BoatData { get; set; }
        public FinancialData FinancialData { get; set; }
        public GuaranteeData GuaranteeData { get; set; }
    }
    
    public class FormattedTemplateData
    {
        public Dictionary<string, string> FormattedAmounts { get; set; }
        public Dictionary<string, string> FormattedDates { get; set; }
        public Dictionary<string, string> FormattedBoatInfo { get; set; }
        public Dictionary<string, string> FormattedGuarantees { get; set; }
    }
}
```

### 7. Error Handling Pattern

#### Comprehensive Error Management
```csharp
public class ErrorHandlingPattern
{
    public class ErrorHandler
    {
        private readonly ITracingService tracingService;
        
        public void ExecuteWithErrorHandling(Action operation, string operationName)
        {
            try
            {
                tracingService.Trace($"Starting operation: {operationName}");
                operation();
                tracingService.Trace($"Completed operation: {operationName}");
            }
            catch (FaultException<OrganizationServiceFault> ex)
            {
                var errorMessage = $"CRM Error in {operationName}: {ex.Detail.Message}";
                tracingService.Trace(errorMessage);
                throw new InvalidPluginExecutionException(errorMessage, ex);
            }
            catch (InvalidPluginExecutionException)
            {
                // Re-throw plugin exceptions as-is
                throw;
            }
            catch (Exception ex)
            {
                var errorMessage = $"Unexpected error in {operationName}: {ex.Message}";
                tracingService.Trace($"{errorMessage}\nStack Trace: {ex.StackTrace}");
                throw new InvalidPluginExecutionException(errorMessage, ex);
            }
        }
        
        public T ExecuteWithErrorHandling<T>(Func<T> operation, string operationName, T defaultValue = default(T))
        {
            try
            {
                tracingService.Trace($"Starting operation: {operationName}");
                var result = operation();
                tracingService.Trace($"Completed operation: {operationName}");
                return result;
            }
            catch (Exception ex)
            {
                var errorMessage = $"Error in {operationName}: {ex.Message}";
                tracingService.Trace(errorMessage);
                
                if (defaultValue != null)
                {
                    tracingService.Trace($"Returning default value for {operationName}");
                    return defaultValue;
                }
                
                throw new InvalidPluginExecutionException(errorMessage, ex);
            }
        }
        
        public void ValidateEntity(Entity entity, string[] requiredFields)
        {
            var missingFields = new List<string>();
            
            foreach (var field in requiredFields)
            {
                if (!CommonMethods.IsAttributeHasValue(entity, field))
                {
                    missingFields.Add(field);
                }
            }
            
            if (missingFields.Any())
            {
                throw new InvalidPluginExecutionException(
                    $"Required fields are missing: {string.Join(", ", missingFields)}");
            }
        }
        
        public void ValidateBusinessRules(Entity entity)
        {
            // Example: Boat ownership validation
            if (entity.LogicalName == "omac_boatownership")
            {
                ValidateBoatOwnership(entity);
            }
            
            // Example: Financial validation
            if (HasFinancialData(entity))
            {
                ValidateFinancialData(entity);
            }
        }
        
        private void ValidateBoatOwnership(Entity ownership)
        {
            var boatId = CommonMethods.GetFieldValue<EntityReference>(ownership, "omac_boat")?.Id;
            if (boatId.HasValue)
            {
                var totalOwnership = CalculateTotalOwnership(boatId.Value);
                if (totalOwnership > 100)
                {
                    throw new InvalidPluginExecutionException(
                        $"Total boat ownership cannot exceed 100%. Current total: {totalOwnership}%");
                }
            }
        }
    }
}
```

### 8. Performance Optimization Patterns

#### Bulk Operations Pattern
```csharp
public class PerformanceOptimizationPattern
{
    public class BulkOperationManager
    {
        private readonly IOrganizationService service;
        private readonly ITracingService tracingService;
        
        public void BulkCreateEntities(EntityCollection entities)
        {
            const int batchSize = 100;
            var batches = entities.Entities.Batch(batchSize);
            
            foreach (var batch in batches)
            {
                try
                {
                    var batchCollection = new EntityCollection();
                    batchCollection.Entities.AddRange(batch);
                    
                    ExecuteBulkCreate(batchCollection);
                }
                catch (Exception ex)
                {
                    tracingService.Trace($"Batch operation failed, processing individually: {ex.Message}");
                    ProcessIndividually(batch);
                }
            }
        }
        
        private void ExecuteBulkCreate(EntityCollection entities)
        {
            // Use ExecuteMultiple for bulk operations
            var requestCollection = new ExecuteMultipleRequest
            {
                Settings = new ExecuteMultipleSettings
                {
                    ContinueOnError = false,
                    ReturnResponses = true
                },
                Requests = new OrganizationRequestCollection()
            };
            
            foreach (var entity in entities.Entities)
            {
                requestCollection.Requests.Add(new CreateRequest { Target = entity });
            }
            
            var response = (ExecuteMultipleResponse)service.Execute(requestCollection);
            
            // Handle any failures
            if (response.IsFaulted)
            {
                ProcessBulkOperationErrors(response);
            }
        }
        
        private void ProcessIndividually(IEnumerable<Entity> entities)
        {
            foreach (var entity in entities)
            {
                try
                {
                    service.Create(entity);
                }
                catch (Exception ex)
                {
                    tracingService.Trace($"Failed to create entity {entity.LogicalName}: {ex.Message}");
                }
            }
        }
    }
    
    public class QueryOptimizer
    {
        public EntityCollection RetrieveWithOptimization(string entityName, string[] columns, 
                                                        FilterExpression filter)
        {
            var query = new QueryExpression(entityName)
            {
                ColumnSet = new ColumnSet(columns),
                Criteria = filter,
                PageInfo = new PagingInfo
                {
                    Count = 5000,
                    PageNumber = 1
                }
            };
            
            var allResults = new EntityCollection();
            EntityCollection results;
            
            do
            {
                results = service.RetrieveMultiple(query);
                allResults.Entities.AddRange(results.Entities);
                
                query.PageInfo.PageNumber++;
                query.PageInfo.PagingCookie = results.PagingCookie;
                
            } while (results.MoreRecords);
            
            return allResults;
        }
    }
}
```

### 9. Configuration Pattern

#### Centralized Configuration Management
```csharp
public class ConfigurationPattern
{
    public class ConfigurationManager
    {
        private readonly IOrganizationService service;
        private static readonly Dictionary<string, object> ConfigCache = new Dictionary<string, object>();
        
        public T GetConfiguration<T>(string configKey, T defaultValue = default(T))
        {
            if (ConfigCache.ContainsKey(configKey))
            {
                return (T)ConfigCache[configKey];
            }
            
            var configValue = RetrieveConfigurationValue(configKey);
            
            if (configValue != null)
            {
                var convertedValue = ConvertValue<T>(configValue);
                ConfigCache[configKey] = convertedValue;
                return convertedValue;
            }
            
            return defaultValue;
        }
        
        private string RetrieveConfigurationValue(string configKey)
        {
            var query = new QueryExpression("configuration")
            {
                ColumnSet = new ColumnSet("value"),
                Criteria = new FilterExpression
                {
                    Conditions = 
                    {
                        new ConditionExpression("key", ConditionOperator.Equal, configKey)
                    }
                }
            };
            
            var results = service.RetrieveMultiple(query);
            return results.Entities.FirstOrDefault()?.GetAttributeValue<string>("value");
        }
        
        private T ConvertValue<T>(string value)
        {
            return (T)Convert.ChangeType(value, typeof(T));
        }
    }
    
    public static class ConfigurationKeys
    {
        public const string SageExportPath = "sage.export.path";
        public const string DefaultCurrency = "default.currency";
        public const string MaxRetryAttempts = "integration.max.retry.attempts";
        public const string EmailNotificationEnabled = "email.notification.enabled";
        public const string DocumentTemplateVersion = "document.template.version";
    }
}
```

### 10. Logging and Monitoring Pattern

#### Comprehensive Logging Framework
```csharp
public class LoggingPattern
{
    public class Logger
    {
        private readonly ITracingService tracingService;
        private readonly IOrganizationService service;
        
        public void LogInfo(string message, string category = "General")
        {
            tracingService.Trace($"[INFO] [{category}] {message}");
            CreateLogEntry("Information", message, category);
        }
        
        public void LogWarning(string message, string category = "General")
        {
            tracingService.Trace($"[WARNING] [{category}] {message}");
            CreateLogEntry("Warning", message, category);
        }
        
        public void LogError(string message, Exception exception = null, string category = "General")
        {
            var fullMessage = exception != null ? 
                $"{message}\nException: {exception.Message}\nStack Trace: {exception.StackTrace}" : 
                message;
            
            tracingService.Trace($"[ERROR] [{category}] {fullMessage}");
            CreateLogEntry("Error", fullMessage, category);
        }
        
        public void LogPerformance(string operation, TimeSpan duration, bool success = true)
        {
            var message = $"Operation: {operation}, Duration: {duration.TotalMilliseconds}ms, Success: {success}";
            tracingService.Trace($"[PERFORMANCE] {message}");
            CreateLogEntry("Performance", message, "Performance");
        }
        
        private void CreateLogEntry(string level, string message, string category)
        {
            try
            {
                var logEntry = new Entity("system_log");
                logEntry["level"] = level;
                logEntry["message"] = message;
                logEntry["category"] = category;
                logEntry["timestamp"] = DateTime.UtcNow;
                logEntry["source"] = "Marine Insurance CRM";
                
                service.Create(logEntry);
            }
            catch (Exception ex)
            {
                // Fallback to tracing service only
                tracingService.Trace($"Failed to create log entry: {ex.Message}");
            }
        }
    }
    
    public class PerformanceMonitor
    {
        private readonly Logger logger;
        
        public T MonitorPerformance<T>(Func<T> operation, string operationName)
        {
            var stopwatch = System.Diagnostics.Stopwatch.StartNew();
            var success = false;
            
            try
            {
                var result = operation();
                success = true;
                return result;
            }
            catch (Exception ex)
            {
                logger.LogError($"Performance monitored operation failed: {operationName}", ex);
                throw;
            }
            finally
            {
                stopwatch.Stop();
                logger.LogPerformance(operationName, stopwatch.Elapsed, success);
            }
        }
    }
}
```

## Best Practices Summary

### 1. Code Organization
- **Consistent naming conventions** across all modules
- **Modular design** with clear separation of concerns
- **Reusable utility classes** (CommonMethods pattern)
- **Standardized error handling** throughout the system

### 2. Performance Guidelines
- **Use bulk operations** for multiple record processing
- **Implement proper caching** for frequently accessed data
- **Optimize queries** with targeted column sets and filters
- **Monitor and log performance** metrics

### 3. Security Considerations
- **Validate all inputs** before processing
- **Use proper authentication** for external integrations
- **Encrypt sensitive data** in transit and at rest
- **Implement proper access controls** based on user roles

### 4. Maintainability
- **Comprehensive logging** for troubleshooting
- **Clear documentation** of business logic
- **Consistent code patterns** across modules
- **Version control** and deployment procedures

### 5. Integration Standards
- **Standardized error handling** for external systems
- **Retry mechanisms** for transient failures
- **Proper timeout handling** for external calls
- **Comprehensive monitoring** of integration health

These technical patterns provide a solid foundation for developing, maintaining, and extending the Marine Insurance CRM system while ensuring consistency, performance, and reliability across all components.
