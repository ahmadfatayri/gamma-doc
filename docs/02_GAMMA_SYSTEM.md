# GAMMA System - Core Business Engine

## System Architecture

```mermaid
graph TB
    subgraph "GAMMA System Modules"
        OPP[Opportunity Plugin]
        QUOTE[Quote Plugin]
        ORDER[Order Plugin]
        OPPROD[OpportunityProduct Plugin]
        QPROD[QuoteProduct Plugin]
        BOAT[Boat Plugin]
        CLAIMS[GestionDeSinistre Plugin]
        INVOICE[InvoiceTemplate Plugin]
        CLAIM_EXP[Claim Export to Sage]
        ORDER_EXP[Order Export to Sage]
        WEB[WebResources]
        AVENANT[Order.CopyOrderDataToAvenant]
    end
    
    subgraph "Business Process Flow"
        LEAD[Lead] --> OPP
        OPP --> QUOTE
        QUOTE --> ORDER
        ORDER --> POLICY[Active Policy]
        POLICY --> CLAIMS
        CLAIMS --> SETTLEMENT[Settlement]
    end
    
    subgraph "Data Integration"
        SAGE[(Sage ERP)]
        OMAC_DB[(OMAC Database)]
        CRM[(Dynamics 365)]
    end
    
    ORDER_EXP --> SAGE
    CLAIM_EXP --> SAGE
    BOAT --> OMAC_DB
    WEB --> OMAC_DB
```

## Module Details

### 1. Opportunity Plugin
**Purpose**: Manages opportunity data copying and relationship preservation

**Key Functions**:
- Copies opportunity data to quotes
- Preserves entity relationships
- Handles guarantee associations
- Manages territory and coverage data

**Technical Implementation**:
```csharp
// Opportunity to Quote data copying
public void CopyOpportunityToQuote(Entity opportunity, Entity quote)
{
    // Copy basic fields
    CopyBasicFields(opportunity, quote);
    
    // Copy related entities
    CopyTerritories(opportunity.Id, quote.Id);
    CopyCapitaux(opportunity.Id, quote.Id);
    CopyDeductibles(opportunity.Id, quote.Id);
    
    // Preserve relationships
    PreserveGuaranteeRelationships(opportunity.Id, quote.Id);
}
```

### 2. Quote Plugin
**Purpose**: Handles quote data processing and order conversion

**Key Functions**:
- Processes quote calculations
- Manages quote-to-order conversion
- Handles financial aggregations
- Maintains data consistency

**Business Logic Flow**:
```
Quote Creation → Financial Calculations → Relationship Copying → Order Conversion
```

### 3. Order Plugin
**Purpose**: Core order processing and avenant management

**Key Functions**:
- Order creation and management
- Avenant (policy amendment) processing
- Financial calculations
- Status management

**Avenant Processing**:
```csharp
public void ProcessAvenant(Entity order)
{
    if (IsAvenant(order))
    {
        var parentOrder = GetParentOrder(order);
        CopyParentOrderData(parentOrder, order);
        CalculateAvenantAdjustments(order);
        UpdateFinancialData(order);
    }
}
```

### 4. OpportunityProduct Plugin
**Purpose**: Manages opportunity product relationships and guarantees

**Key Functions**:
- Product-guarantee associations
- Pricing calculations
- Coverage management
- Relationship maintenance

### 5. QuoteProduct Plugin
**Purpose**: Handles quote product processing

**Key Functions**:
- Quote product creation
- Guarantee associations
- Price calculations
- Product relationship management

### 6. Boat Plugin
**Purpose**: Marine asset integration and data synchronization

**Key Functions**:
- OMAC system integration
- Boat data synchronization
- Asset relationship management
- External data updates

**Integration Flow**:
```
Boat Update → OMAC API Call → Data Synchronization → Relationship Updates
```

### 7. GestionDeSinistre (Claims) Plugin
**Purpose**: Comprehensive claims management system

**Key Functions**:
- Claims creation and processing
- Payment management
- Multi-currency handling
- Financial calculations

**Claims Process Flow**:
```mermaid
graph LR
    REPORT[Claim Report] --> CREATE[Create Claim]
    CREATE --> COPY[Copy Policy Data]
    COPY --> PROCESS[Process Payments]
    PROCESS --> SETTLE[Settlement]
    SETTLE --> EXPORT[Export to Sage]
```

### 8. InvoiceTemplate Plugin
**Purpose**: Professional invoice template population

**Key Functions**:
- Template field population
- Financial data formatting
- Multi-currency support
- Professional document generation

### 9. Claim Export to Sage
**Purpose**: Claims financial data export to ERP

**Key Functions**:
- Multi-currency export
- Payment data formatting
- ERP integration
- Financial reconciliation

**Export Process**:
```csharp
public void ExportClaimToSage(Entity claim)
{
    var financialData = ExtractFinancialData(claim);
    var formattedData = FormatForSage(financialData);
    var csvContent = GenerateCSV(formattedData);
    ExportToSage(csvContent);
}
```

### 10. Order Export to Sage
**Purpose**: Order financial data export to ERP

**Key Functions**:
- Order financial export
- Premium data formatting
- Multi-currency handling
- ERP synchronization

### 11. WebResources
**Purpose**: Client-side functionality and user interface

**Components**:
- **JavaScript libraries** for form scripting
- **HTML dialogs** for user interaction
- **CSS styling** for professional appearance
- **OMAC integration** scripts

**Key Scripts**:
- `omac_ClubYear.js` - Club year calculations
- `omac_SecuriteRetroCommission.js` - UI control logic
- `omac_Boatscripts.js` - Boat update functionality

### 12. Order.CopyOrderDataToAvenant (Legacy)
**Purpose**: Legacy avenant processing (disabled)

**Status**: Replaced by improved avenant processing
**Note**: Maintained for compatibility but not actively used

## Data Flow Architecture

### Primary Business Flow
```mermaid
sequenceDiagram
    participant User
    participant Opportunity
    participant Quote
    participant Order
    participant Claims
    participant Sage
    
    User->>Opportunity: Create Opportunity
    Opportunity->>Quote: Copy Data
    Quote->>Quote: Calculate Pricing
    User->>Order: Convert to Order
    Order->>Order: Process Policy
    User->>Claims: Report Claim
    Claims->>Claims: Process Settlement
    Claims->>Sage: Export Financial Data
    Order->>Sage: Export Policy Data
```

## Technical Patterns

### Data Copying Pattern
```csharp
public void CopyEntityData(Entity source, Entity target, string[] fieldsToCopy)
{
    foreach (var field in fieldsToCopy)
    {
        if (source.Contains(field))
        {
            target[field] = source[field];
        }
    }
}
```

### Relationship Preservation Pattern
```csharp
public void PreserveRelationships(Guid sourceId, Guid targetId, string relationshipName)
{
    var relatedEntities = GetRelatedEntities(sourceId, relationshipName);
    foreach (var entity in relatedEntities)
    {
        CreateRelationship(targetId, entity.Id, relationshipName);
    }
}
```

### Financial Calculation Pattern
```csharp
public decimal CalculatePremium(Entity policy)
{
    var basePremium = GetBasePremium(policy);
    var taxes = CalculateTaxes(basePremium);
    var fees = CalculateFees(policy);
    return basePremium + taxes + fees;
}
```

## Integration Points

### Sage ERP Integration
- **CSV Export**: Financial data export
- **Multi-currency**: Currency conversion handling
- **Account mapping**: Chart of accounts integration
- **Reconciliation**: Financial data matching

### OMAC Database Integration
- **Boat data**: Marine asset information
- **API calls**: Real-time data synchronization
- **Data validation**: External data verification
- **Update notifications**: Change notifications

## Performance Considerations

### Optimization Strategies
- **Bulk operations** for multiple record processing
- **Efficient queries** with targeted column sets
- **Caching** for frequently accessed data
- **Asynchronous processing** for long-running operations

### Error Handling
- **Depth control** to prevent recursion
- **Transaction management** for data consistency
- **Logging and tracing** for debugging
- **User-friendly error messages**
