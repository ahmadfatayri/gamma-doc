# OMAC System - Marine Specialization Platform

## System Architecture

```mermaid
graph TB
    subgraph "OMAC Core Modules"
        GARANTIES[Garanties Management]
        BOAT_OWN[Boat Ownership]
        BOAT_EXCH[Boat Exchange]
        BOAT_TEMP[Boat Template]
        DOC_LIB[Document Library]
    end
    
    subgraph "OMAC Business Modules"
        OPP[Opportunity Management]
        QUOTE[Quote Management]
        ORDER[Order Management]
        CLAIMS[Claims Management]
        INVOICE[Invoice Template]
    end
    
    subgraph "OMAC Integration Modules"
        PAYMENT_IMP[Payment Import]
        SAGE_EXP[Sage Export]
        TASK[Task Management]
        AVENANT_DOC[Avenant Documents]
    end
    
    subgraph "OMAC Workflow Modules"
        AUTONUMBER[Quote Autonumbering]
        FRACTION[Payment Fractionation]
        BOATT[Boat Contact Sync]
        GARANTIES_ASSOC[Garanties Association]
    end
```

## Module Categories

### Core Marine Asset Management

#### 1. Boat Ownership Management
**Purpose**: Comprehensive boat ownership tracking and validation

**Key Features**:
- Ownership percentage validation (≤100%)
- Multi-party ownership support
- Owner detail synchronization
- Contact type management

**Validation Logic**:
```csharp
public double ValidateOwnershipShares(Guid boatId)
{
    var totalShares = GetTotalOwnershipShares(boatId);
    if (totalShares > 100)
    {
        throw new InvalidPluginExecutionException(
            $"Share (%) can't be greater than 100, current value is: {totalShares}");
    }
    return totalShares;
}
```

#### 2. Boat Exchange Management
**Purpose**: Fleet and individual boat exchange automation

**Exchange Scenarios**:
```mermaid
graph LR
    FLEET[Fleet Selection] --> BOATS[Multiple Boats]
    BOAT[Individual Boat] --> FLEET_ASSIGN[Fleet Assignment]
    BOATS --> EXCHANGE[Exchange Records]
    FLEET_ASSIGN --> EXCHANGE
```

**Processing Logic**:
```csharp
public void ProcessBoatExchange(Entity boatExchange)
{
    if (HasFleetReference(boatExchange))
    {
        ProcessFleetExchange(boatExchange);
    }
    else if (HasBoatReference(boatExchange))
    {
        ProcessIndividualBoatExchange(boatExchange);
    }
}
```

#### 3. Boat Template Generation
**Purpose**: Professional boat proposal template creation

**Template Process**:
```
Boat Data → Owner Information → Document Template → Professional Output
```

### Document and Template Management

#### 4. Document Library Generation
**Purpose**: Chapter-based document compilation system

**Document Structure**:
```csharp
public void GenerateDocumentLibrary(EntityReference orderRef)
{
    var contractNumber = ExtractContractNumber(orderRef);
    var certificateNumber = GenerateCertificateNumber(orderRef);
    var chapterContent = CompileChapterContent(orderRef);
    
    CreateDocumentLibraryEntity(contractNumber, certificateNumber, chapterContent);
}
```

#### 5. Avenant Document Templates
**Purpose**: Policy amendment document field population

**Template Fields**:
- Boat specifications (Builder, Year, Length, Tonnage, etc.)
- Additional assured information
- Manager details
- Loss payee information

#### 6. Invoice Template Management
**Purpose**: Advanced invoice template population

**Financial Formatting**:
```csharp
public void PopulateInvoiceTemplate(Entity order)
{
    var financialData = ExtractFinancialData(order);
    var currencySymbol = GetCurrencySymbol(order);
    
    FormatAmountsWithCurrency(financialData, currencySymbol);
    PopulateTemplateFields(financialData);
}
```

### Business Process Enhancement

#### 7. Opportunity Management
**Purpose**: Marine asset association and financial rollups

**Asset Association Logic**:
```csharp
public void AssociateMarineAssets(Entity opportunity)
{
    var marineType = GetMarineType(opportunity);
    
    if (marineType == MarineType.IndividualBoat)
    {
        AssociateIndividualBoat(opportunity);
    }
    else if (marineType == MarineType.Fleet)
    {
        AssociateFleetBoats(opportunity);
    }
}
```

#### 8. Order Management
**Purpose**: Comprehensive order processing with avenant support

**Avenant Processing Flow**:
```mermaid
sequenceDiagram
    participant User
    participant Order
    participant Parent
    participant Financial
    participant Documents
    
    User->>Order: Create Avenant
    Order->>Parent: Fetch Parent Order
    Parent->>Order: Copy Data
    Order->>Financial: Calculate Adjustments
    Financial->>Documents: Update Templates
    Documents->>User: Generate Documents
```

#### 9. Quote Management
**Purpose**: Quote financial rollups and guarantee management

**Rollup Fields**:
- Total retrocession
- Total premium TTC
- Fonds Barnier
- Commission amounts
- Tax calculations

#### 10. Claims Management (OMAC Version)
**Purpose**: Marine-specific claims processing

**Claims Lifecycle**:
```
Claim Creation → Order Data Copy → Payment Processing → Document Generation → Financial Export
```

### Payment and Financial Processing

#### 11. Payment Fractionation
**Purpose**: Multi-frequency payment scheduling and invoicing

**Payment Frequencies**:
- Single payment (Annual)
- Semi-annual (2 payments)
- Quarterly (4 payments)
- Monthly (12 payments)

**Multi-Party Invoicing**:
```csharp
public void CreatePaymentFractionation(Entity fractionnement)
{
    CreateClientInvoice(fractionnement);      // Type: 100000002
    CreateSecurityInvoices(fractionnement);   // Type: 100000000
    CreateRetrocessionInvoices(fractionnement); // Type: 100000001
}
```

#### 12. Payment Import (Sage Integration)
**Purpose**: Automated payment file processing

**File Processing Flow**:
```
Upload .txt File → Parse Lines → Validate Data → Create Records → Bulk Processing
```

**Data Validation**:
- 11-column format validation
- Date format parsing (DDMMYY)
- Amount validation
- Account number verification

### Guarantee and Coverage Management

#### 13. Garanties Management
**Purpose**: Comprehensive guarantee association system

**Relationship Management**:
```csharp
public void ManageGuaranteeRelationships(string relationshipName, EntityReference target)
{
    if (relationshipName == "omac_opportunityproduct_new_garantie")
    {
        UpdateOpportunityProductGuarantees(target);
    }
    else if (relationshipName == "omac_new_garantie_new_gestiondesinistres_new_g")
    {
        UpdateClaimsGuarantees(target);
    }
}
```

#### 14. Garanties Association Resource
**Purpose**: Dynamic guarantee association via GUID strings

**Association Logic**:
```csharp
public void AssociateGuarantees(Entity target, string guaranteeGuids)
{
    var guaranteeIds = guaranteeGuids.Split(',');
    var entityReferences = new EntityReferenceCollection();
    
    foreach (var id in guaranteeIds)
    {
        if (!string.IsNullOrEmpty(id))
        {
            entityReferences.Add(new EntityReference("new_garantie", new Guid(id)));
        }
    }
    
    service.Associate(target.LogicalName, target.Id, relationship, entityReferences);
}
```

### Workflow and Automation

#### 15. Quote Autonumbering
**Purpose**: Standardized marine quote numbering

**Number Format**:
```csharp
public string GenerateQuoteNumber(string year, string letter, string activity, string numeroBis)
{
    return $"{year}{letter}{activity}{numeroBis} ";
}
```

#### 16. Task Management
**Purpose**: Task security and dynamic view management

**Security Controls**:
- User-based access restrictions
- Dynamic view creation/deletion
- Task operation limitations

#### 17. Boat Contact Synchronization
**Purpose**: Owner contact information sync

**Sync Fields**:
- Contact address → Boat address
- Contact birth date → Boat DOB
- Real-time synchronization

#### 18. Sage CSV Export
**Purpose**: Comprehensive financial data export

**Export Types**:
- Order data export
- Avenant data export
- Payment data export
- Multi-currency handling

## Integration Architecture

### External System Connections

```mermaid
graph TB
    subgraph "OMAC System"
        MODULES[OMAC Modules]
    end
    
    subgraph "External Systems"
        SAGE[(Sage ERP)]
        OMAC_DB[(OMAC Marine DB)]
        BANK[(Banking Systems)]
        DOC[(Document Systems)]
    end
    
    MODULES -->|CSV Export| SAGE
    MODULES -->|API Calls| OMAC_DB
    MODULES -->|Payment Files| BANK
    MODULES -->|Templates| DOC
```

### Data Flow Patterns

#### Payment Processing Flow
```mermaid
sequenceDiagram
    participant User
    participant System
    participant Validation
    participant Processing
    participant Export
    
    User->>System: Upload Payment File
    System->>Validation: Parse and Validate
    Validation->>Processing: Create Payment Records
    Processing->>Export: Export to Sage
    Export->>User: Confirmation
```

#### Document Generation Flow
```mermaid
sequenceDiagram
    participant Order
    participant Template
    participant Data
    participant Document
    participant Client
    
    Order->>Template: Trigger Generation
    Template->>Data: Extract Information
    Data->>Template: Populate Fields
    Template->>Document: Generate Document
    Document->>Client: Deliver Professional Document
```

## Technical Implementation Patterns

### Multi-Entity Processing
```csharp
public void ProcessMultipleEntities<T>(EntityCollection entities, Action<T> processor) where T : Entity
{
    foreach (var entity in entities.Entities.Cast<T>())
    {
        try
        {
            processor(entity);
        }
        catch (Exception ex)
        {
            LogError($"Error processing entity {entity.Id}: {ex.Message}");
        }
    }
}
```

### Currency Handling
```csharp
public class CurrencyProcessor
{
    public decimal ConvertCurrency(decimal amount, string fromCurrency, string toCurrency, int agencyType)
    {
        var exchangeRate = GetExchangeRate(fromCurrency, toCurrency);
        
        return agencyType switch
        {
            1 => amount / exchangeRate,  // Monaco (EUR base)
            2 => amount * exchangeRate,  // Dubai (AED base)
            _ => amount
        };
    }
}
```

### Template Population
```csharp
public void PopulateTemplate(Entity sourceEntity, Dictionary<string, string> fieldMappings)
{
    foreach (var mapping in fieldMappings)
    {
        var sourceField = mapping.Key;
        var templateField = mapping.Value;
        
        if (sourceEntity.Contains(sourceField))
        {
            var value = FormatFieldValue(sourceEntity[sourceField]);
            UpdateTemplateField(templateField, value);
        }
    }
}
```

## Performance and Scalability

### Optimization Strategies
- **Bulk operations** for multi-record processing
- **Efficient queries** with targeted column selection
- **Caching mechanisms** for frequently accessed data
- **Asynchronous processing** for long-running operations

### Error Handling and Resilience
- **Comprehensive validation** at all entry points
- **Graceful degradation** for non-critical failures
- **Detailed logging** for troubleshooting
- **Transaction management** for data consistency
