# Claims Management - Business User Guide

## Overview

This guide explains how to work with claims in the GAMMA Marine Insurance CRM system. The claims management module handles the complete claims lifecycle from first notice of loss through settlement and closure. Claims are directly integrated with active policies (orders) and maintain the same comprehensive structure as opportunities, quotes, and orders.

Based on the system architecture, claims maintain full integration with the policy structure, including the same 8-entity framework as opportunities, quotes, and orders:

**Core Tabs Structure:**
1. **General** - Core claim information and setup
2. **Timeline** - Activity and communication tracking  
3. **Zone Géographique** - Geographic coverage areas
4. **Capitaux** - Coverage amounts and values
5. **Deductibles** - Deductible structures
6. **Sécurités** - Risk distribution and securities
7. **Intervenants** - Participants and stakeholders
8. **Opérations Financières** - Financial operations and settlements
9. **Recours** - Recovery and subrogation activities
10. **Doc Library** - Document management
11. **CRM Documents** - CRM document storage
12. **Related** - Related records and activities

This ensures complete claims processing capabilities within the familiar GAMMA structure, maintaining consistency across the entire insurance lifecycle.

---

## 1. Claims List View - Gestion de sinistres actifs

![Claims List View](../images/claims_list.png)

### What You See
The "Gestion de sinistres actifs" (Active Claims Management) displays a comprehensive view of all active marine insurance claims with detailed tracking information in a tabular format.

### Exact Screen Elements:

#### **Top Navigation Bar**
- **Dynamics 365** and **GAMMA CRM** branding
- **Search bar** in the center for quick claims lookup
- **SANDBOX** environment indicator
- **User profile** and settings (top right)

#### **Left Navigation Panel**
- **Home**: Main dashboard access
- **Recent**: Recently viewed records
- **Pinned**: Bookmarked items
- **Dashboards**: Analytics and reports
- **Customer**: Customer management section
- **Market process** (expanded section):
  - **Opportunities**: Opportunity management
  - **Quotes**: Quote management
  - **Orders**: Policy orders
  - **Claims**: Current active view (claims processing)

#### **Main Content Area**
- **View Title**: "Gestion de sinistres actifs" with dropdown selector
- **Toolbar**: Focused view, Show Chart, New, Delete, Refresh, Import Statements, Visualize this view, Email a Link, Flow, Run Report options
- **List Controls**: Edit columns, Edit filters, Filter by keyword

#### **Claims List Columns (Exact)**
- **Name**: Claim identifier and reference (e.g., "test jpp", "test SSC")
- **Order**: Related policy/order reference
- **Boat**: Vessel information
- **Claim Ref**: Claim reference number
- **Claim Date**: Date of claim/incident
- **Claim Evaluation**: Claim amount or evaluation
- **Nature and Situation**: Claim type and status
- **Created On**: Claim creation date
- **Owner**: Claims handler assigned

#### **Visible Claims Examples**
- "test jpp" - VAS Liability 2025 vessel claim
- "test SSC" - BABY NAUTICA vessel claim
- Claims with evaluation amounts (€100,000.00)
- Various claim dates and statuses

### Business Value
This view provides instant access to your entire active claims portfolio, enabling efficient management of marine insurance claims processing, tracking of claim progress, and coordination of settlement activities.

---

## 2. Claims Detail View - General Information

![Claims General](../images/claims_details_1.png)

### What You See
The claims detail page showing comprehensive marine insurance claim information following the same structure as opportunities, quotes, and orders.

### Exact Screen Elements:

#### **Top Header Bar**
- **Navigation**: Back arrow, Save, Save & Close, New, Delete, Refresh, Check Access
- **Claim Title**: "test SSC - Saved"
- **Record Type**: "Claim"
- **GAMMA Admin**: Owner information in top right
- **Share**: Dropdown selector in top right

#### **Tab Navigation**
- **General** (currently active)
- **Timeline**: Activity and communication tracking
- **Zone Géographique**: Geographic coverage areas
- **Capitaux**: Coverage amounts and values
- **Deductibles**: Deductible structures
- **Sécurités**: Risk distribution and securities
- **Intervenants**: Participants and stakeholders
- **Opérations Financières**: Financial operations
- **Recours**: Recovery and subrogation
- **Doc Library**: Document management
- **CRM Documents**: CRM document storage
- **Related**: Related records and activities

#### **Left Panel - Claim Information**
- **Statut général** (General Status) section
- **Sinistre numéro** (Claim Number): System reference (2 012 W-GLL-100160-2C1)
- **Claim Type**: Claim classification
- **N° de Contrat** (Contract Number): Policy reference (2 012 W-GLL-100160)
- **Date d'effet** (Effective Date): Policy effective date
- **Référence assureur** (Insurer Reference): External reference
- **Sous-catégorie** (Sub-category): Claim categorization
- **Client**: Client information with lookup
- **Débiteur** (Debtor): Debtor information with lookup

#### **Center Panel - Incident Details**
- **Ouvertures** (Openings) section with dropdown
- **Nom** (Name): "test SSC"
- **Contrat** (Contract): Contract lookup with "BABY NAUTICA - BABY NAUTICA" reference
- **Localisation du risque** (Risk Location): "UL"
- **Date d'échéance** (Due Date): 09/05/2026
- **Référence appariteur** (Lead Underwriter Reference)
- **Agence** (Agency): Europe
- **Frais** (Fees): "BABY NAUTICA"
- **Police physique** (Physical Policy): "Non"

#### **Right Panel - Financial Information**
- **Devise** (Currency)
- **Date de déclaration** (Declaration Date)
- **Date du sinistre** (Claim Date): 19/11/2025
- **Nuit Assurante** (Insurance Night)
- **Frais Evaluation** (Evaluation Fees)
- **Nature et situation** (Nature and Situation)
- **Coverage** section
- **Timeline** section with activity tracking

### Business Value
This comprehensive view provides everything needed to manage a marine insurance claim, including incident details, coverage analysis, and settlement processing.

#### **Claims Timeline and Activity Management**
The timeline section within the General tab tracks all claims-related activities throughout the claims lifecycle:

**Timeline Features:**
- **First Notice of Loss**: Initial claim reporting and setup
- **Investigation Activities**: Adjuster assignments and investigations
- **Coverage Determinations**: Coverage analysis and decisions
- **Reserve Adjustments**: Reserve changes and approvals
- **Settlement Activities**: Payment processing and closures

**Activity Types:**
- **Claim Reporting**: Initial loss notification and setup
- **Investigation**: Adjuster activities and fact-finding
- **Coverage Analysis**: Coverage verification and determination
- **Settlement Processing**: Payment approvals and disbursements
- **Client Communications**: Insured and claimant interactions

#### **Coverage Verification and Analysis**
The coverage verification functionality ensures proper coverage determination:

**Coverage Features:**
- **Automatic Verification**: System verification against policy terms
- **Deductible Application**: Automatic deductible calculations
- **Limit Verification**: Coverage limit validation
- **Exclusion Analysis**: Policy exclusion evaluation

**Coverage Components:**
- **Policy Validation**: Confirm policy was in force at time of loss
- **Geographic Coverage**: Verify incident occurred within covered territory
- **Cause of Loss**: Confirm covered peril caused the loss
- **Deductible Calculation**: Apply appropriate deductibles

#### **Reserve Management**
The reserve management process handles claim reserve establishment and adjustments:

**Reserve Features:**
- **Initial Reserves**: Establish initial loss reserves
- **Reserve Adjustments**: Modify reserves based on investigation
- **Approval Workflows**: Management approval for reserve changes
- **Reserve Reporting**: Financial reporting and tracking

**Reserve Components:**
- **Loss Reserves**: Estimated claim settlement amount
- **Expense Reserves**: Estimated adjustment and legal costs
- **Total Incurred**: Combined loss and expense reserves
- **Reserve History**: Track all reserve adjustments

---

## 3. Claims Timeline and Activity Tracking

![Claims Timeline](../images/claims_details_2.png)

### What You See
The Timeline tab manages all claims-related activities, communications, and workflow tracking throughout the claims lifecycle.

### Exact Screen Elements:

#### **Header Information**
- **Claim**: "test SSC - Saved"
- **Tab Navigation**: General, **Timeline** (active), Zone Géographique, Capitaux, etc.
- **Claim Type**: "Claim"

#### **Timeline Activity Grid**
- **Subject**: Activity descriptions and titles
- **Regarding Entity**: Related entity references
- **Priority**: Activity priority levels
- **Regarding**: Related record information
- **Condition**: Activity status and conditions
- **State**: Current activity state
- **Activity Type**: Type of activity or communication

#### **Activity Management Features**
- **Activity Tracking**: Complete chronological activity log
- **Communication History**: All claim-related communications
- **Workflow Management**: Claims processing workflow steps
- **Status Updates**: Claims status progression tracking
- **Document Activities**: Document creation and modification tracking

### Business Value
Timeline management ensures:
- **Complete Audit Trail**: Full history of claims processing activities
- **Communication Tracking**: All stakeholder communications documented
- **Workflow Coordination**: Proper claims processing workflow management
- **Status Transparency**: Clear visibility into claims progression

---

## 4. Geographic Coverage Management - Zone Géographique

![Geographic Coverage](../images/claims_details_3.png)

### What You See
The Zone Géographique tab manages all geographic coverage areas and navigation restrictions related to the marine insurance claim.

### Exact Screen Elements:

#### **Header Information**
- **Claim**: "test SSC - Saved"
- **Tab Navigation**: General, Timeline, **Zone Géographique** (active), Capitaux, etc.
- **Claim Type**: "Claim"

#### **Geographic Coverage Grid**
- **New Territoire**: Add new territory/coverage areas
- **Add Existing Territoire**: Link existing geographic territories
- **Refresh**: Update geographic data

#### **Territory Information Fields**
- **Boat Navigation Area**: Vessel navigation zones and areas
- **Boat**: Vessel reference (BABY NAUTICA)
- **Zone de navigation**: Navigation zone classifications
- **Opt/Typ code**: Operational/Type codes
- **Ville**: Cities and ports
- **Pays**: Countries and jurisdictions
- **Commentaires**: Comments and notes
- **Opportunity**: Related opportunity references
- **Quote**: Related quote references
- **Order**: Related order/policy references

### Business Value
Geographic coverage management for claims ensures:
- **Incident Location Verification**: Confirm incident occurred within covered territory
- **Coverage Validation**: Verify geographic coverage applies to claim location
- **Jurisdiction Compliance**: Ensure proper legal jurisdiction for claims processing
- **Risk Assessment**: Understand geographic risk factors related to the claim

---

## 5. Coverage Amounts Management - Capitaux

![Coverage Amounts](../images/claims_details_4.png)

### What You See
The Capitaux tab displays all insurance coverage amounts and values related to the marine insurance claim.

### Exact Screen Elements:

#### **Header Information**
- **Claim**: "test SSC - Saved"
- **Tab Navigation**: General, Timeline, Zone Géographique, **Capitaux** (active), etc.
- **Claim Type**: "Claim"

#### **Coverage Amounts Grid**
- **New Capitaux**: Add new coverage amounts
- **Add Existing Capitaux**: Link existing coverage amounts
- **Refresh**: Update coverage data

#### **Coverage Information Fields**
- **Garantie**: Coverage/guarantee types
- **Boat / Fleet Boat**: Vessel references (BABY NAUTICA)
- **Designation**: Coverage descriptions
- **Valeur**: Coverage values and amounts
- **NKOHL date**: Coverage dates
- **Taux de prime**: Premium rates
- **Calcul de prime**: Premium calculations
- **Currency**: Coverage currency

#### **Visible Coverage Examples**
- **Crew Accident & Illness**: BABY NAUTICA coverage (150,000,000.00 US Dollar)
- **Protection & Indemnity**: BABY NAUTICA coverage (150,000,000.00 US Dollar)

### Business Value
Coverage amounts management for claims ensures:
- **Coverage Verification**: Confirm available coverage limits for claim settlement
- **Limit Validation**: Verify claim amounts against policy limits
- **Currency Management**: Handle multi-currency claims and settlements
- **Premium Impact**: Understand coverage costs related to claims

---

## 6. Deductible Structure Management

![Deductibles](../images/claims_details_5.png)

### What You See
The Deductibles tab manages all deductible structures and self-insured retention amounts related to the marine insurance claim.

### Exact Screen Elements:

#### **Document Management Grid**
- **Claim Documents**: All claim-related documentation
- **Document Categories**: Photos, reports, correspondence, legal documents
- **Version Control**: Document revision tracking
- **Access Control**: Secure document sharing and permissions

#### **Document Types**
- **Loss Documentation**: Photos, damage reports, incident reports
- **Investigation Reports**: Adjuster reports, expert reports, surveys
- **Correspondence**: Email, letters, claim communications
- **Legal Documents**: Litigation documents, legal opinions
- **Settlement Documents**: Settlement agreements, releases, receipts

### Business Value
Document management provides:
- **Complete Documentation**: Comprehensive claim file management
- **Legal Protection**: Proper documentation for legal requirements
- **Efficient Processing**: Organized document access and retrieval
- **Audit Compliance**: Complete documentation audit trail

---

## 7. Investigation and Adjuster Management

![Investigation Management](../images/claims_details_6.png)

### What You See
The Investigation interface manages all claims investigation activities and adjuster assignments.

### Exact Screen Elements:

#### **Investigation Activities Grid**
- **Adjuster Assignments**: Claims adjuster assignments and responsibilities
- **Investigation Tasks**: Investigation activities and milestones
- **Expert Appointments**: Marine surveyors, engineers, legal experts
- **Investigation Status**: Investigation progress and completion

#### **Investigation Components**
- **Scene Investigation**: Incident site examination and documentation
- **Witness Interviews**: Witness statements and testimony
- **Expert Analysis**: Technical analysis and expert opinions
- **Documentation Review**: Policy review, maintenance records, logs
- **Cause Determination**: Root cause analysis and findings

### Business Value
Investigation management ensures:
- **Thorough Investigation**: Comprehensive fact-finding and analysis
- **Expert Coordination**: Proper use of marine experts and specialists
- **Timely Processing**: Efficient investigation and decision-making
- **Quality Control**: Proper investigation standards and procedures

---

## 8. Subrogation and Recovery Management

![Subrogation Management](../images/claims_details_7.png)

### What You See
The Subrogation interface manages all recovery activities and third-party claims.

### Exact Screen Elements:

#### **Recovery Activities Grid**
- **Subrogation Opportunities**: Potential third-party recovery actions
- **Recovery Actions**: Active subrogation and recovery efforts
- **Recovery Results**: Successful recoveries and collections
- **Legal Actions**: Litigation and legal recovery proceedings

#### **Recovery Types**
- **Third-Party Liability**: Recovery from liable third parties
- **Product Liability**: Recovery from manufacturers and suppliers
- **Salvage Recovery**: Recovery from salvage operations
- **General Average**: General average contributions and recoveries
- **Collision Recovery**: Recovery from other vessel operators

### Business Value
Subrogation management provides:
- **Cost Recovery**: Maximize recovery from responsible parties
- **Legal Coordination**: Proper legal action coordination
- **Financial Optimization**: Reduce net claim costs through recovery
- **Industry Relationships**: Maintain marine industry relationships

---

## 9. Reinsurance and Market Coordination

![Reinsurance Coordination](../images/claims_details_8.png)

### What You See
The Reinsurance interface manages coordination with reinsurers and following markets for claim processing.

### Exact Screen Elements:

#### **Market Coordination Grid**
- **Reinsurer Notifications**: Reinsurer claim notifications and reporting
- **Market Participation**: Insurer and reinsurer claim participation
- **Settlement Coordination**: Coordinated settlement approvals
- **Recovery Allocation**: Recovery distribution among markets

#### **Coordination Activities**
- **Claim Notifications**: Timely notification to all markets
- **Investigation Coordination**: Shared investigation activities
- **Settlement Approvals**: Market approval for settlements
- **Recovery Distribution**: Proper allocation of recoveries
- **Reporting Requirements**: Regulatory and market reporting

### Business Value
Market coordination ensures:
- **Proper Notifications**: Timely and accurate market notifications
- **Coordinated Response**: Unified approach to claim handling
- **Settlement Efficiency**: Streamlined settlement approvals
- **Relationship Management**: Maintain market relationships

---

## 10. Claims Analytics and Reporting

![Claims Analytics](../images/claims_details_9.png)

### What You See
The Analytics interface provides comprehensive claims performance tracking and reporting capabilities.

### Exact Screen Elements:

#### **Performance Metrics Grid**
- **Claims Statistics**: Claim frequency, severity, and trends
- **Settlement Analysis**: Settlement patterns and performance
- **Reserve Analysis**: Reserve accuracy and development
- **Cost Analysis**: Claims costs and expense management

#### **Reporting Features**
- **Dashboard Views**: Key performance indicators and metrics
- **Trend Analysis**: Historical claims patterns and trends
- **Benchmarking**: Industry and peer comparisons
- **Regulatory Reporting**: Required regulatory claims reporting

### Business Value
Claims analytics provide:
- **Performance Insight**: Understanding of claims performance and trends
- **Cost Management**: Identification of cost control opportunities
- **Risk Assessment**: Claims experience for underwriting and pricing
- **Strategic Planning**: Data-driven claims management decisions

---

## 11. Claims Closure and File Management

![Claims Closure](../images/claims_details_10.png)

### What You See
The Claims Closure interface manages the final closure process and file archival for completed claims.

### Exact Screen Elements:

#### **Closure Process Grid**
- **Closure Requirements**: Final closure checklist and requirements
- **Final Settlements**: Final settlement documentation and approvals
- **File Completion**: Complete file documentation and archival
- **Closure Approvals**: Management approvals for claim closure

#### **Closure Activities**
- **Final Payments**: Complete all outstanding payments
- **Documentation Review**: Ensure complete file documentation
- **Recovery Completion**: Finalize all recovery activities
- **Regulatory Compliance**: Meet all regulatory closure requirements
- **File Archival**: Proper file storage and retention

### Business Value
Proper claims closure ensures:
- **Complete Resolution**: Full claim resolution and closure
- **Regulatory Compliance**: Meet all regulatory requirements
- **File Integrity**: Proper documentation and record retention
- **Performance Analysis**: Accurate claims statistics and analysis

---

## Navigation Tips for Users

### Quick Navigation:
1. **Use the search bar** to find claims quickly by number or insured
2. **Filter by status** to focus on active, pending, or closed claims
3. **Use different views** to organize your claims workload
4. **Check the timeline** for recent claims activity and updates

### Best Practices:
1. **Prompt reporting** for timely claims processing
2. **Complete documentation** for thorough claims files
3. **Regular reserve reviews** to ensure accurate reserving
4. **Timely communications** with all parties involved

### Efficiency Tips:
1. **Use automated processes** for routine claims activities
2. **Leverage system integrations** for coverage verification
3. **Monitor key metrics** for performance management
4. **Maintain regular contact** with adjusters and experts

---

## Summary

The Claims Management module provides a comprehensive platform for managing marine insurance claims throughout their complete lifecycle. From first notice of loss through investigation, settlement, and closure, this system ensures professional claims handling, accurate coverage determination, and efficient settlement processing.

The sophisticated integration with policy information enables automatic coverage verification, proper deductible application, and coordinated settlement processing. The system supports all aspects of marine claims management including investigation coordination, reserve management, settlement processing, and recovery activities, providing a complete claims management solution for marine insurance professionals.
