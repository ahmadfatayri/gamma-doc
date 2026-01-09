# Data Model - Entity Relationships and Structure

## Overview

This document details the complete data model of the Marine Insurance CRM system, including entity relationships, field structures, and data flow patterns.

## Core Entity Architecture

```mermaid
erDiagram
    OPPORTUNITY ||--o{ QUOTE : "generates"
    QUOTE ||--o{ ORDER : "converts_to"
    ORDER ||--o{ CLAIM : "spawns"
    ORDER ||--o{ AVENANT : "amends"
    
    OPPORTUNITY ||--o{ OPPORTUNITY_PRODUCT : "contains"
    QUOTE ||--o{ QUOTE_PRODUCT : "contains"
    ORDER ||--o{ ORDER_PRODUCT : "contains"
    
    BOAT ||--o{ BOAT_OWNERSHIP : "owned_by"
    FLEET ||--o{ BOAT : "contains"
    CONTACT ||--o{ BOAT_OWNERSHIP : "owns"
    
    GARANTIE ||--o{ OPPORTUNITY_PRODUCT : "covers"
    GARANTIE ||--o{ QUOTE_PRODUCT : "covers"
    GARANTIE ||--o{ ORDER_PRODUCT : "covers"
    
    ORDER ||--o{ SECURITY : "distributed_to"
    ORDER ||--o{ RETROCESSION : "reinsured_by"
    ORDER ||--o{ CAPITAUX : "valued_at"
    ORDER ||--o{ TERRITORY : "covers_area"
    
    CLAIM ||--o{ QUITTANCE : "paid_via"
    FRACTIONNEMENT ||--o{ RESULT_FRACTIONNEMENT : "creates"
```

## Primary Business Entities

### 1. Opportunity Entity
**Logical Name**: `opportunity`
**Purpose**: Initial sales opportunity tracking

**Key Fields**:
```csharp
public class OpportunityFields
{
    public string Name { get; set; }                    // Opportunity name
    public EntityReference CustomerId { get; set; }     // Client reference
    public OptionSetValue MarineType { get; set; }      // Individual/Fleet
    public EntityReference BoatId { get; set; }         // Single boat reference
    public EntityReference FleetId { get; set; }        // Fleet reference
    public Money EstimatedValue { get; set; }           // Estimated premium
    public DateTime EstimatedCloseDate { get; set; }    // Expected close
    
    // Financial rollup fields
    public Money TotalTaxes { get; set; }
    public Money TotalRetrocession { get; set; }
    public Money TotalPremiumTTC { get; set; }
    public Money TotalCommission { get; set; }
    public Money FondsBarnier { get; set; }
    public Money FGTI { get; set; }
}
```

**Relationships**:
- **1:N** with OpportunityProduct
- **N:N** with Boat (via omac_Opportunity_crec1_boat_crec1_boat)
- **1:N** with Quote
- **1:N** with Security (Repartition)

### 2. Quote Entity
**Logical Name**: `quote`
**Purpose**: Insurance quotation management

**Key Fields**:
```csharp
public class QuoteFields
{
    public string QuoteNumber { get; set; }
    public EntityReference OpportunityId { get; set; }
    public EntityReference CustomerId { get; set; }
    public DateTime EffectiveDate { get; set; }
    public DateTime ExpirationDate { get; set; }
    public Money TotalAmount { get; set; }
    
    // OMAC-specific rollup fields
    public Money TotalRetrocession { get; set; }
    public Money TotalPartDePrimeTTC { get; set; }
    public Money FondsBarnier { get; set; }
    public Money Commission { get; set; }
    public Money TotalTaxes { get; set; }
    public Money TotalPremiumTTC { get; set; }
}
```

### 3. Order Entity (Policy)
**Logical Name**: `salesorder`
**Purpose**: Active insurance policy management

**Key Fields**:
```csharp
public class OrderFields
{
    public string OrderNumber { get; set; }
    public string ContractNumber { get; set; }         // new_ndecontrat
    public EntityReference QuoteId { get; set; }
    public EntityReference CustomerId { get; set; }
    public DateTime EffectiveDate { get; set; }        // new_datedeffet
    public DateTime CancellationDate { get; set; }     // new_datedannulation
    public Money TotalAmount { get; set; }
    
    // Avenant fields
    public EntityReference AvenantContract { get; set; } // new_avenantaucontrat
    public OptionSetValue AvenantType { get; set; }      // new_typedavenant
    public DateTime AvenantDate { get; set; }            // omac_datedavenant
    public string Duration { get; set; }                 // new_durejours
    
    // Financial fields
    public Money PremiumNetToPay { get; set; }          // omac_primenetapayer
    public Money TotalTaxes { get; set; }               // fraistotaux
    public Money ProfessionalFees { get; set; }         // honoraires
    public Money ProfessionalFeesVAT { get; set; }      // honorairestva
    public Money TotalAmountAll { get; set; }           // montanttotalamount
}
```

### 4. Claim Entity (GestionDeSinistre)
**Logical Name**: `new_gestiondesinistres`
**Purpose**: Insurance claims management

**Key Fields**:
```csharp
public class ClaimFields
{
    public string ClaimNumber { get; set; }
    public EntityReference ContractId { get; set; }     // new_contrat
    public DateTime ClaimDate { get; set; }
    public DateTime ReportDate { get; set; }
    public OptionSetValue ClaimStatus { get; set; }     // new_statutgnral
    public string ClaimDescription { get; set; }
    public Money EstimatedAmount { get; set; }
    public Money ReserveAmount { get; set; }
    public Money PaidAmount { get; set; }
    public Money DeductibleAmount { get; set; }         // franchise
    public Money RetainedEvaluation { get; set; }       // évaluation retenue
}
```

## Marine Asset Entities

### 5. Boat Entity
**Logical Name**: `crec1_boat`
**Purpose**: Individual boat/vessel management

**Key Fields**:
```csharp
public class BoatFields
{
    public string BoatName { get; set; }               // crec1_name
    public string Builder { get; set; }                // Constructor
    public int YearBuilt { get; set; }                 // Year of construction
    public decimal Length { get; set; }                // Length in meters
    public decimal Tonnage { get; set; }               // Gross tonnage
    public string HullMaterial { get; set; }           // Hull material
    public string BoatClass { get; set; }              // Classification
    public string IMONumber { get; set; }              // IMO number
    public string MMSINumber { get; set; }             // MMSI number
    public string Flag { get; set; }                   // Flag state
    public string Usage { get; set; }                  // Commercial/Pleasure
    
    // Owner synchronization fields
    public EntityReference BoatOwnerId { get; set; }   // crec1_boatownerid
    public string OwnerAddress { get; set; }           // omac_address
    public DateTime OwnerDOB { get; set; }             // omac_dob
    public string BoatOwnerDetails { get; set; }       // omac_boatownerdetails
}
```

### 6. Fleet Entity
**Logical Name**: `new_fleet`
**Purpose**: Fleet management for multiple vessels

**Key Fields**:
```csharp
public class FleetFields
{
    public string FleetName { get; set; }
    public EntityReference FleetManager { get; set; }
    public string FleetType { get; set; }
    public int TotalVessels { get; set; }
    public Money TotalValue { get; set; }
    public string OperatingArea { get; set; }
}
```

### 7. Boat Ownership Entity
**Logical Name**: `omac_boatownership`
**Purpose**: Boat ownership percentage tracking

**Key Fields**:
```csharp
public class BoatOwnershipFields
{
    public EntityReference BoatId { get; set; }        // omac_boat
    public EntityReference OwnerId { get; set; }       // Contact/Account
    public decimal SharePercentage { get; set; }       // omac_sharepercentage
    public DateTime OwnershipStartDate { get; set; }
    public DateTime OwnershipEndDate { get; set; }
    public OptionSetValue OwnershipType { get; set; }
}
```

## Product and Coverage Entities

### 8. Garantie Entity (Coverage/Guarantee)
**Logical Name**: `new_garantie`
**Purpose**: Insurance coverage definitions

**Key Fields**:
```csharp
public class GarantieFields
{
    public string GarantieName { get; set; }           // new_name
    public string Description { get; set; }
    public OptionSetValue CoverageType { get; set; }
    public Money MaxCoverage { get; set; }
    public decimal DeductiblePercentage { get; set; }
    public Money MinimumPremium { get; set; }
    public bool IsActive { get; set; }
}
```

### 9. OpportunityProduct Entity
**Logical Name**: `opportunityproduct`
**Purpose**: Products within opportunities

**Key Fields**:
```csharp
public class OpportunityProductFields
{
    public EntityReference OpportunityId { get; set; }
    public EntityReference ProductId { get; set; }
    public decimal Quantity { get; set; }
    public Money PricePerUnit { get; set; }
    public Money ExtendedAmount { get; set; }
    public string GarantiesGuid { get; set; }          // omac_garantiesguid
    public string GarantiesDisplay { get; set; }       // Display field for guarantees
}
```

## Financial Entities

### 10. Security Entity (Risk Distribution)
**Logical Name**: `new_repartition`
**Purpose**: Risk distribution among insurers

**Key Fields**:
```csharp
public class SecurityFields
{
    public string SecurityName { get; set; }           // new_name
    public EntityReference OpportunityId { get; set; } // new_opportunite
    public EntityReference QuoteId { get; set; }
    public EntityReference OrderId { get; set; }
    public EntityReference InsurerId { get; set; }     // new_assureur
    public decimal SharePercentage { get; set; }       // Percentage of risk
    public Money PremiumShare { get; set; }            // new_partdeprime
    public OptionSetValueCollection Garanties { get; set; } // omac_garantie3
}
```

### 11. Retrocession Entity
**Logical Name**: `new_rtrocession`
**Purpose**: Reinsurance arrangements

**Key Fields**:
```csharp
public class RetrocessionFields
{
    public EntityReference OrderId { get; set; }
    public EntityReference ReinsurerId { get; set; }   // new_dbiteur
    public OptionSetValue RetrocessionType { get; set; } // new_type
    public Money RetrocessionAmount { get; set; }      // new_montantdertrocession
    public decimal RetrocessionPercentage { get; set; }
    public DateTime EffectiveDate { get; set; }
    public DateTime ExpirationDate { get; set; }
}
```

### 12. Fractionnement Entity
**Logical Name**: `new_fractionnement`
**Purpose**: Payment fractionation setup

**Key Fields**:
```csharp
public class FractionnementFields
{
    public EntityReference OrderId { get; set; }       // new_comfractionid
    public int PaymentFrequency { get; set; }          // new_rcurrencepaiement
    public DateTime EffectiveDate { get; set; }        // new_datedeffet
    public DateTime DueDate { get; set; }              // new_datedchance
    public string PaymentTerms { get; set; }           // omac_payementterm
    public Money TotalAmount { get; set; }
}
```

### 13. Result Fractionnement Entity
**Logical Name**: `new_rsultatfractionnement`
**Purpose**: Individual payment records from fractionation

**Key Fields**:
```csharp
public class ResultFractionnementFields
{
    public EntityReference FractionnementId { get; set; } // new_comfractionid
    public OptionSetValue PaymentType { get; set; }       // new_type
    public Money Amount { get; set; }                     // new_montant
    public EntityReference Debtor { get; set; }           // new_dbiteur
    public EntityReference Insurer { get; set; }          // new_assureur
    public DateTime PaymentDate { get; set; }
    public string PaymentReference { get; set; }
}
```

## Document and Template Entities

### 14. Document Library Generation Entity
**Logical Name**: `omac_doclibrary_gen`
**Purpose**: Document template data compilation

**Key Fields**:
```csharp
public class DocLibraryGenFields
{
    public EntityReference OrderId { get; set; }       // omac_order
    public EntityReference OpportunityId { get; set; } // omac_opportunity
    public EntityReference BoatId { get; set; }        // omac_boat
    public string OrderReference { get; set; }         // omac_orderreference
    public int CertificateNumber { get; set; }         // omac_certificatenumber
    public string SteamshipCoverRef { get; set; }      // omac_steamshipcoverref
    
    // Dynamic chapter fields
    public string Chapter1 { get; set; }               // omac_chapter1
    public string Chapter2 { get; set; }               // omac_chapter2
    // ... up to omac_chapter20
}
```

### 15. Boat Owners for Template Entity
**Logical Name**: `omac_boatownersfortemplate`
**Purpose**: Template-specific boat owner information

**Key Fields**:
```csharp
public class BoatOwnersTemplateFields
{
    public EntityReference DocLibraryGenId { get; set; } // omac_doclibrarygen
    public string OwnerName { get; set; }               // omac_name
    public string OwnerAddress { get; set; }            // omac_address
    public DateTime DateOfBirth { get; set; }           // omac_dob
    public string Nationality { get; set; }             // omac_nationality
    public string PlaceOfBirth { get; set; }            // omac_placeofbirth
}
```

## Integration Entities

### 16. Sage Import Entity
**Logical Name**: `omac_sageimport`
**Purpose**: Sage ERP import management

**Key Fields**:
```csharp
public class SageImportFields
{
    public string ImportName { get; set; }
    public DateTime ImportDate { get; set; }
    public OptionSetValue ImportStatus { get; set; }
    public int TotalRecords { get; set; }
    public int ProcessedRecords { get; set; }
    public int ErrorRecords { get; set; }
    public string ErrorLog { get; set; }
}
```

### 17. Sage Import Details Entity
**Logical Name**: `omac_sageimportdetails`
**Purpose**: Individual import record details

**Key Fields**:
```csharp
public class SageImportDetailsFields
{
    public EntityReference SageImportId { get; set; }  // omac_sageimport
    public string OrderNumber { get; set; }            // omac_ordernumber
    public bool ValidLine { get; set; }                // omac_validline
    public DateTime TransactionDate { get; set; }
    public Money Amount { get; set; }
    public string Currency { get; set; }
    public string AccountNumber { get; set; }
    public string Reference { get; set; }
    public string ErrorMessage { get; set; }
}
```

## Relationship Mapping

### Many-to-Many Relationships

#### 1. Opportunity-Boat Relationship
**Relationship Name**: `omac_Opportunity_crec1_boat_crec1_boat`
**Purpose**: Associates opportunities with boats (individual or fleet)

#### 2. Product-Garantie Relationships
- **`omac_opportunityproduct_new_garantie`**: OpportunityProduct to Garantie
- **`omac_quoteproduct_new_garantie`**: QuoteProduct to Garantie  
- **`omac_orderproduct_new_garantie`**: OrderProduct to Garantie

#### 3. Security-Garantie Relationship
**Relationship Name**: `omac_new_repartition_new_garantie`
**Purpose**: Associates securities with their covered guarantees

#### 4. Capitaux-Garantie Relationship
**Relationship Name**: `omac_new_garantie_new_capitaux`
**Purpose**: Associates coverage amounts with guarantees

#### 5. Claims-Garantie Relationship
**Relationship Name**: `omac_new_garantie_new_gestiondesinistres_new_g`
**Purpose**: Associates claims with applicable guarantees

### One-to-Many Relationships

#### Primary Business Flow
```
Opportunity (1) → (N) Quote → (1) Order → (N) Avenant
                           ↓
                    (N) Claim → (N) Payment
```

#### Asset Management Flow
```
Fleet (1) → (N) Boat → (N) BoatOwnership → (1) Contact
                   ↓
            (N) BoatExchange
```

#### Financial Flow
```
Order (1) → (N) Security
        → (N) Retrocession  
        → (N) Capitaux
        → (N) Territory
        → (1) Fractionnement → (N) ResultFractionnement
```

## Data Validation Rules

### Business Rules Implementation

#### 1. Boat Ownership Validation
```csharp
// Total ownership cannot exceed 100%
public void ValidateBoatOwnership(Guid boatId)
{
    var totalShares = GetTotalOwnershipShares(boatId);
    if (totalShares > 100)
    {
        throw new InvalidPluginExecutionException(
            $"Total ownership shares cannot exceed 100%. Current: {totalShares}%");
    }
}
```

#### 2. Guarantee Association Validation
```csharp
// Ensure guarantees are properly associated
public void ValidateGuaranteeAssociation(string guaranteeGuids)
{
    if (!string.IsNullOrEmpty(guaranteeGuids))
    {
        var guids = guaranteeGuids.Split(',');
        foreach (var guid in guids)
        {
            if (!IsValidGuid(guid))
            {
                throw new InvalidPluginExecutionException($"Invalid guarantee GUID: {guid}");
            }
        }
    }
}
```

#### 3. Financial Validation
```csharp
// Validate currency and exchange rates
public void ValidateFinancialData(Entity entity)
{
    var currency = GetCurrency(entity);
    var exchangeRate = GetExchangeRate(entity);
    
    if (exchangeRate <= 0)
    {
        throw new InvalidPluginExecutionException("Exchange rate must be greater than zero");
    }
}
```

## Performance Optimization

### Indexing Strategy
- **Primary Keys**: All entity IDs
- **Foreign Keys**: All lookup fields
- **Search Fields**: Name, number, and reference fields
- **Date Fields**: Effective dates, creation dates
- **Financial Fields**: Amount fields for reporting

### Query Optimization
- **Column Sets**: Use targeted column sets in queries
- **FetchXML**: Optimize with proper filters and joins
- **Bulk Operations**: Use EntityCollection for multiple records
- **Caching**: Cache frequently accessed lookup data

### Data Archival
- **Completed Claims**: Archive after settlement
- **Expired Quotes**: Archive after expiration
- **Historical Data**: Move to archive tables
- **Document Storage**: External document management system
