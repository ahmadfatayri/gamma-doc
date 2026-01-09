# Integration Architecture - External System Connectivity

## Overview

This document details all external system integrations, data exchange patterns, and connectivity architecture for the Marine Insurance CRM system.

## Integration Landscape

```mermaid
graph TB
    subgraph "Marine Insurance CRM"
        GAMMA[GAMMA System]
        OMAC[OMAC System]
        CRM[(Dynamics 365 Database)]
    end
    
    subgraph "Financial Systems"
        SAGE[(Sage ERP)]
        BANK[Banking Systems]
        PAYMENT[Payment Processors]
    end
    
    subgraph "Marine Data Systems"
        OMAC_DB[(OMAC Marine Database)]
        LLOYD[Lloyd's Database]
        MARITIME[Maritime Authorities]
    end
    
    subgraph "Document Systems"
        DOC_GEN[Document Generation]
        EMAIL[Email Systems]
        PRINT[Print Services]
    end
    
    subgraph "External APIs"
        CURRENCY[Currency Exchange APIs]
        WEATHER[Weather Services]
        TRACKING[Vessel Tracking]
    end
    
    GAMMA -->|CSV Export| SAGE
    OMAC -->|CSV Export| SAGE
    OMAC -->|Payment Files| BANK
    GAMMA -->|API Calls| OMAC_DB
    OMAC -->|REST API| OMAC_DB
    OMAC -->|Templates| DOC_GEN
    GAMMA -->|Notifications| EMAIL
    OMAC -->|Exchange Rates| CURRENCY
```

## Primary Integration Points

### 1. Sage ERP Integration

#### Architecture Overview
```mermaid
sequenceDiagram
    participant CRM as Marine CRM
    participant CSV as CSV Generator
    participant FILE as File System
    participant SAGE as Sage ERP
    participant RECON as Reconciliation
    
    CRM->>CSV: Financial Data
    CSV->>FILE: Generate CSV File
    FILE->>SAGE: Import CSV
    SAGE->>RECON: Process Transactions
    RECON->>CRM: Confirmation/Errors
```

#### Export Modules
**GAMMA System Exports:**
- **Order Export to Sage**: Policy financial data
- **Claim Export to Sage**: Claims payment data

**OMAC System Exports:**
- **Order Export to Saga**: Enhanced order export with avenant support
- **Payment Import**: Sage payment file processing

#### CSV Export Format
```csharp
public class SageExportRecord
{
    public DateTime TransactionDate { get; set; }
    public string AccountCode { get; set; }
    public decimal Amount { get; set; }
    public string Currency { get; set; }
    public string Reference { get; set; }
    public string Description { get; set; }
    public string DocumentType { get; set; }
    public string ClientCode { get; set; }
}
```

#### Export Process Flow
```csharp
// GAMMA Order Export
public void ExportOrderToSage(Entity order)
{
    // Extract financial data
    var premiumData = ExtractPremiumData(order);
    var taxData = ExtractTaxData(order);
    var commissionData = ExtractCommissionData(order);
    
    // Format for Sage
    var csvRecords = new List<SageExportRecord>();
    csvRecords.AddRange(FormatPremiumRecords(premiumData));
    csvRecords.AddRange(FormatTaxRecords(taxData));
    csvRecords.AddRange(FormatCommissionRecords(commissionData));
    
    // Generate CSV
    var csvContent = GenerateCSV(csvRecords);
    
    // Export to Sage
    ExportToSageSystem(csvContent);
}
```

#### Multi-Currency Handling
```csharp
public class CurrencyConverter
{
    public decimal ConvertAmount(decimal amount, string fromCurrency, string toCurrency, int agencyType)
    {
        var exchangeRate = GetExchangeRate(fromCurrency, toCurrency);
        
        return agencyType switch
        {
            1 => amount / exchangeRate,  // Monaco (EUR base) - Division
            2 => amount * exchangeRate,  // Dubai (AED base) - Multiplication
            _ => amount                  // No conversion
        };
    }
}
```

### 2. OMAC Marine Database Integration

#### Connection Architecture
```mermaid
graph LR
    subgraph "CRM System"
        BOAT[Boat Plugin]
        WEB[Web Resources]
        SCRIPTS[JavaScript]
    end
    
    subgraph "OMAC Database"
        API[REST API]
        BOAT_DATA[(Boat Data)]
        FLEET_DATA[(Fleet Data)]
        OWNER_DATA[(Owner Data)]
    end
    
    BOAT -->|HTTP POST| API
    WEB -->|AJAX Calls| API
    SCRIPTS -->|REST Calls| API
    API --> BOAT_DATA
    API --> FLEET_DATA
    API --> OWNER_DATA
```

#### API Integration Patterns
```javascript
// Client-side OMAC integration (omac_Boatscripts.js)
function updateOMACBoatData(boatId, boatData) {
    var xhr = new XMLHttpRequest();
    xhr.open('POST', 'https://omac-api.example.com/boats/update', true);
    xhr.setRequestHeader('Content-Type', 'application/json');
    xhr.setRequestHeader('Authorization', 'Bearer ' + getAuthToken());
    
    xhr.onreadystatechange = function() {
        if (xhr.readyState === 4) {
            if (xhr.status === 200) {
                console.log('OMAC update successful');
                refreshBoatData();
            } else {
                console.error('OMAC update failed:', xhr.responseText);
            }
        }
    };
    
    xhr.send(JSON.stringify({
        boatId: boatId,
        data: boatData,
        timestamp: new Date().toISOString()
    }));
}
```

#### Server-side Integration
```csharp
// GAMMA Boat Plugin - OMAC Integration
public void SynchronizeWithOMAC(Entity boat)
{
    var omacData = new
    {
        BoatId = boat.Id,
        Name = boat.GetAttributeValue<string>("crec1_name"),
        Builder = boat.GetAttributeValue<string>("builder"),
        YearBuilt = boat.GetAttributeValue<int>("yearbuilt"),
        Length = boat.GetAttributeValue<decimal>("length"),
        // ... other boat properties
    };
    
    var httpClient = new HttpClient();
    var jsonContent = JsonConvert.SerializeObject(omacData);
    var content = new StringContent(jsonContent, Encoding.UTF8, "application/json");
    
    var response = await httpClient.PostAsync("https://omac-api.example.com/boats/sync", content);
    
    if (!response.IsSuccessStatusCode)
    {
        throw new InvalidPluginExecutionException($"OMAC sync failed: {response.StatusCode}");
    }
}
```

### 3. Payment Processing Integration

#### Payment Import Architecture
```mermaid
flowchart TD
    A[Banking System] --> B[Generate Payment File]
    B --> C[Upload to CRM]
    C --> D[OMAC Payment Import Plugin]
    D --> E[Parse File Content]
    E --> F[Validate Data]
    F --> G[Create Payment Records]
    G --> H[Bulk Processing]
    H --> I[Update Order Status]
    I --> J[Export to Sage]
```

#### File Processing Logic
```csharp
// OMAC Payment Import Plugin
public void ProcessPaymentFile(Entity noteEntity)
{
    // Decode Base64 file content
    var documentBody = noteEntity.GetAttributeValue<string>("documentbody");
    var fileContent = Convert.FromBase64String(documentBody);
    var textData = Encoding.UTF8.GetString(fileContent);
    
    // Parse lines (semicolon-delimited)
    var lines = Regex.Split(textData, @"\r\n|\r|\n")
                    .Where(line => !string.IsNullOrWhiteSpace(line))
                    .ToArray();
    
    var paymentRecords = new EntityCollection();
    
    foreach (var line in lines)
    {
        var columns = line.Split(';');
        
        if (ValidatePaymentLine(columns))
        {
            var paymentRecord = CreatePaymentRecord(columns);
            paymentRecords.Entities.Add(paymentRecord);
        }
    }
    
    // Bulk create payment records
    BulkCreatePayments(paymentRecords);
}

private Entity CreatePaymentRecord(string[] columns)
{
    var payment = new Entity("omac_sageimportdetails");
    
    // Parse date (DDMMYY format)
    if (columns[4].Length == 6)
    {
        var day = columns[4].Substring(0, 2);
        var month = columns[4].Substring(2, 2);
        var year = "20" + columns[4].Substring(4, 2);
        
        if (DateTime.TryParseExact($"{year}-{month}-{day}", "yyyy-MM-dd", 
            CultureInfo.InvariantCulture, DateTimeStyles.None, out var date))
        {
            payment["omac_transactiondate"] = date;
        }
    }
    
    // Parse amount
    if (decimal.TryParse(columns[6], out var amount))
    {
        payment["omac_amount"] = new Money(amount);
    }
    
    // Other fields
    payment["omac_accountnumber"] = columns[1];
    payment["omac_reference"] = columns[8];
    payment["omac_currency"] = columns[7];
    
    return payment;
}
```

### 4. Document Generation Integration

#### Template System Architecture
```mermaid
graph TB
    subgraph "CRM Data"
        ORDER[Order Data]
        BOAT[Boat Data]
        CLIENT[Client Data]
        FINANCIAL[Financial Data]
    end
    
    subgraph "Template Engine"
        DOC_LIB[Document Library Generator]
        TEMPLATE[Template Processor]
        FORMAT[Formatter]
    end
    
    subgraph "Output Systems"
        PDF[PDF Generator]
        EMAIL[Email System]
        PRINT[Print Queue]
        STORAGE[Document Storage]
    end
    
    ORDER --> DOC_LIB
    BOAT --> DOC_LIB
    CLIENT --> DOC_LIB
    FINANCIAL --> DOC_LIB
    
    DOC_LIB --> TEMPLATE
    TEMPLATE --> FORMAT
    
    FORMAT --> PDF
    FORMAT --> EMAIL
    FORMAT --> PRINT
    FORMAT --> STORAGE
```

#### Document Generation Process
```csharp
// OMAC Document Library Generation
public void GenerateDocument(EntityReference entityRef, string documentType)
{
    // Compile comprehensive data
    var documentData = new DocumentData
    {
        OrderData = GetOrderDetails(entityRef.Id),
        BoatData = GetBoatInformation(entityRef.Id),
        ClientData = GetClientInformation(entityRef.Id),
        FinancialData = GetFinancialData(entityRef.Id),
        GuaranteeData = GetGuaranteeData(entityRef.Id)
    };
    
    // Generate chapter content
    var chapters = GenerateChapterContent(documentData);
    
    // Create document library entity
    var docLibrary = new Entity("omac_doclibrary_gen");
    docLibrary["omac_orderreference"] = documentData.OrderData.ContractNumber;
    docLibrary["omac_certificatenumber"] = GenerateCertificateNumber();
    
    // Populate dynamic chapters
    for (int i = 1; i <= chapters.Count; i++)
    {
        docLibrary[$"omac_chapter{i}"] = chapters[i-1];
    }
    
    // Boat template fields
    PopulateBoatTemplateFields(docLibrary, documentData.BoatData);
    
    // Financial template fields
    PopulateFinancialTemplateFields(docLibrary, documentData.FinancialData);
    
    service.Create(docLibrary);
}

private void PopulateBoatTemplateFields(Entity docLibrary, BoatData boatData)
{
    var boatLabels = "BUILDER:\nYEAR BUILT:\nLENGTH:\nTONNAGE:\nCLASS:\nIMO:\nMMSI:\nFLAG:\nUSE:";
    var boatValues = $"{boatData.Builder}\n{boatData.YearBuilt}\n{boatData.Length}m\n" +
                    $"{boatData.Tonnage}T\n{boatData.Class}\n{boatData.IMO}\n" +
                    $"{boatData.MMSI}\n{boatData.Flag}\n{boatData.Usage}";
    
    docLibrary["omac_boatlabels"] = boatLabels;
    docLibrary["omac_boatdata"] = boatValues;
}
```

### 5. Currency Exchange Integration

#### Exchange Rate Service
```csharp
public class CurrencyExchangeService
{
    private readonly HttpClient _httpClient;
    private readonly string _apiKey;
    
    public async Task<decimal> GetExchangeRate(string fromCurrency, string toCurrency)
    {
        var url = $"https://api.exchangerate-api.com/v4/latest/{fromCurrency}";
        
        try
        {
            var response = await _httpClient.GetStringAsync(url);
            var exchangeData = JsonConvert.DeserializeObject<ExchangeRateResponse>(response);
            
            if (exchangeData.Rates.ContainsKey(toCurrency))
            {
                return exchangeData.Rates[toCurrency];
            }
            
            throw new InvalidOperationException($"Exchange rate not found for {toCurrency}");
        }
        catch (Exception ex)
        {
            // Fallback to cached rates or default rates
            return GetCachedExchangeRate(fromCurrency, toCurrency);
        }
    }
    
    private decimal GetCachedExchangeRate(string fromCurrency, string toCurrency)
    {
        // Retrieve from CRM configuration or cache
        var cacheKey = $"{fromCurrency}_{toCurrency}";
        return GetFromCache(cacheKey) ?? 1.0m; // Default to 1:1 if no rate available
    }
}
```

## Integration Patterns

### 1. Synchronous Integration Pattern
```csharp
public class SynchronousIntegration
{
    public void ProcessImmediately(Entity entity)
    {
        try
        {
            var result = CallExternalSystem(entity);
            UpdateEntityWithResult(entity, result);
        }
        catch (Exception ex)
        {
            LogError(ex);
            throw new InvalidPluginExecutionException($"Integration failed: {ex.Message}");
        }
    }
}
```

### 2. Asynchronous Integration Pattern
```csharp
public class AsynchronousIntegration
{
    public void QueueForProcessing(Entity entity)
    {
        var integrationRequest = new Entity("integration_queue");
        integrationRequest["entity_id"] = entity.Id;
        integrationRequest["entity_type"] = entity.LogicalName;
        integrationRequest["integration_type"] = "external_sync";
        integrationRequest["status"] = new OptionSetValue(1); // Pending
        
        service.Create(integrationRequest);
    }
    
    public void ProcessQueue()
    {
        var pendingRequests = GetPendingIntegrationRequests();
        
        foreach (var request in pendingRequests)
        {
            try
            {
                ProcessIntegrationRequest(request);
                UpdateRequestStatus(request.Id, 2); // Completed
            }
            catch (Exception ex)
            {
                LogError(ex);
                UpdateRequestStatus(request.Id, 3); // Failed
            }
        }
    }
}
```

### 3. Batch Integration Pattern
```csharp
public class BatchIntegration
{
    public void ProcessBatch(EntityCollection entities)
    {
        var batchSize = 100;
        var batches = entities.Entities.Batch(batchSize);
        
        foreach (var batch in batches)
        {
            try
            {
                ProcessEntityBatch(batch);
            }
            catch (Exception ex)
            {
                // Process individually for error isolation
                ProcessIndividually(batch);
            }
        }
    }
}
```

## Error Handling and Resilience

### 1. Retry Mechanisms
```csharp
public class RetryPolicy
{
    public async Task<T> ExecuteWithRetry<T>(Func<Task<T>> operation, int maxRetries = 3)
    {
        var retryCount = 0;
        
        while (retryCount < maxRetries)
        {
            try
            {
                return await operation();
            }
            catch (Exception ex) when (IsRetriableException(ex))
            {
                retryCount++;
                if (retryCount >= maxRetries)
                    throw;
                
                await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, retryCount))); // Exponential backoff
            }
        }
        
        throw new InvalidOperationException("Max retries exceeded");
    }
    
    private bool IsRetriableException(Exception ex)
    {
        return ex is HttpRequestException || 
               ex is TaskCanceledException ||
               ex is SocketException;
    }
}
```

### 2. Circuit Breaker Pattern
```csharp
public class CircuitBreaker
{
    private int _failureCount = 0;
    private DateTime _lastFailureTime = DateTime.MinValue;
    private readonly int _failureThreshold = 5;
    private readonly TimeSpan _timeout = TimeSpan.FromMinutes(5);
    
    public async Task<T> Execute<T>(Func<Task<T>> operation)
    {
        if (_failureCount >= _failureThreshold && 
            DateTime.UtcNow - _lastFailureTime < _timeout)
        {
            throw new InvalidOperationException("Circuit breaker is open");
        }
        
        try
        {
            var result = await operation();
            _failureCount = 0; // Reset on success
            return result;
        }
        catch (Exception)
        {
            _failureCount++;
            _lastFailureTime = DateTime.UtcNow;
            throw;
        }
    }
}
```

### 3. Fallback Strategies
```csharp
public class FallbackHandler
{
    public async Task<ExchangeRate> GetExchangeRateWithFallback(string fromCurrency, string toCurrency)
    {
        try
        {
            // Primary service
            return await _primaryExchangeService.GetRate(fromCurrency, toCurrency);
        }
        catch (Exception)
        {
            try
            {
                // Secondary service
                return await _secondaryExchangeService.GetRate(fromCurrency, toCurrency);
            }
            catch (Exception)
            {
                // Cached/default rate
                return GetCachedRate(fromCurrency, toCurrency);
            }
        }
    }
}
```

## Security and Authentication

### 1. API Authentication
```csharp
public class ApiAuthenticator
{
    public async Task<string> GetAuthToken(string apiEndpoint)
    {
        var credentials = GetStoredCredentials(apiEndpoint);
        
        var authRequest = new
        {
            username = credentials.Username,
            password = credentials.Password,
            grant_type = "client_credentials"
        };
        
        var response = await _httpClient.PostAsync($"{apiEndpoint}/auth/token", 
            new StringContent(JsonConvert.SerializeObject(authRequest)));
        
        var tokenResponse = JsonConvert.DeserializeObject<TokenResponse>(
            await response.Content.ReadAsStringAsync());
        
        return tokenResponse.AccessToken;
    }
}
```

### 2. Data Encryption
```csharp
public class DataEncryption
{
    public string EncryptSensitiveData(string data)
    {
        using (var aes = Aes.Create())
        {
            aes.Key = GetEncryptionKey();
            aes.IV = GetInitializationVector();
            
            using (var encryptor = aes.CreateEncryptor())
            using (var msEncrypt = new MemoryStream())
            using (var csEncrypt = new CryptoStream(msEncrypt, encryptor, CryptoStreamMode.Write))
            using (var swEncrypt = new StreamWriter(csEncrypt))
            {
                swEncrypt.Write(data);
                return Convert.ToBase64String(msEncrypt.ToArray());
            }
        }
    }
}
```

## Monitoring and Logging

### 1. Integration Monitoring
```csharp
public class IntegrationMonitor
{
    public void LogIntegrationAttempt(string systemName, string operation, bool success, TimeSpan duration)
    {
        var logEntry = new Entity("integration_log");
        logEntry["system_name"] = systemName;
        logEntry["operation"] = operation;
        logEntry["success"] = success;
        logEntry["duration_ms"] = (int)duration.TotalMilliseconds;
        logEntry["timestamp"] = DateTime.UtcNow;
        
        service.Create(logEntry);
    }
    
    public IntegrationHealth GetSystemHealth(string systemName)
    {
        var recentLogs = GetRecentIntegrationLogs(systemName, TimeSpan.FromHours(1));
        var successRate = CalculateSuccessRate(recentLogs);
        var averageResponseTime = CalculateAverageResponseTime(recentLogs);
        
        return new IntegrationHealth
        {
            SystemName = systemName,
            SuccessRate = successRate,
            AverageResponseTime = averageResponseTime,
            Status = DetermineHealthStatus(successRate, averageResponseTime)
        };
    }
}
```

### 2. Performance Metrics
```csharp
public class PerformanceTracker
{
    public void TrackIntegrationPerformance(string operation, Action integrationAction)
    {
        var stopwatch = Stopwatch.StartNew();
        var success = false;
        
        try
        {
            integrationAction();
            success = true;
        }
        catch (Exception ex)
        {
            LogError(operation, ex);
            throw;
        }
        finally
        {
            stopwatch.Stop();
            RecordMetrics(operation, stopwatch.Elapsed, success);
        }
    }
}
```

This integration architecture ensures robust, scalable, and secure connectivity between the Marine Insurance CRM and all external systems, providing comprehensive automation while maintaining data integrity and system reliability.
