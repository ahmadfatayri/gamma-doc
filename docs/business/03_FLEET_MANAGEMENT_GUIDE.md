# Fleet Management - Business User Guide

## Overview

This guide explains how to work with fleets in the GAMMA Marine Insurance CRM system. The fleet management module handles collections of vessels owned or managed by a single entity, providing comprehensive fleet oversight, insurance management, and operational coordination. Fleets automatically associate with related boats and integrate with opportunities, policies, and claims processing.

---

## 1. Fleet List View - Active Fleets Dashboard

![Fleet List View](../images/fleet_main_page.png)

### What You See
The "Fleets actifs" (Active Fleets) view displays all active fleet records with their creation dates in a comprehensive list format.

### Exact Screen Elements:

#### **Main Content Area**
- **View Title**: "Fleets actifs" with dropdown selector
- **Toolbar**: Focused view, Show Chart, New, Delete, Refresh, Omac Import, Refresh, Visualize this view, Email a Link, Flow, Run Report, Excel Templates options
- **List Controls**: Edit columns, Edit filters, Filter by keyword

#### **Fleet List Columns (Exact)**
- **Fleet Name**: Complete fleet identification names
- **Created On**: Fleet creation timestamps

#### **Visible Fleet Examples (Exact Names)**
- **4US + 4 UK IR**: 13/05/2025 12:52
- **ABOUT TIME + MY ABOUT TIME**: 13/05/2025 12:52
- **ACALA + CILA**: 13/05/2025 12:04
- **ADIR + ALL ABOUT U**: 13/05/2025 12:52
- **ADORA + ADORAKI**: 13/05/2025 12:26
- **AD-VANTAGE + HUCKLEBERRY + MOBY + OMAHA**: 13/05/2025 12:52
- **AFRICA I + OCEAN PARADISE + SEDATION + TALIA**: 13/05/2025 12:52
- **AIFER + CLELIA III**: 13/05/2025 12:04
- **ALAMSHAR + MAY FLOWERS + POLE POLE + SHERGAR + VALYRA + ZARKAVA**: 13/05/2025 12:52
- **ALEGRIA + LISA**: 13/05/2025 12:26
- **ALLURE + SPLENDIDO**: 13/05/2025 12:52
- **ALMAX + ALMAX SHADOW**: 13/05/2025 12:52
- **ALPHA WAVES & REEL LOVE**: 27/03/2025 13:04
- **ALUNYA + ALUNYA II**: 13/05/2025 12:52
- **AMAZES + MIRELL + PREMUDA + U LANGUS**: 13/05/2025 12:26
- **AMIGOS I PRIMERA**: 13/05/2025 12:52
- **AMO + TT AMO**: 13/05/2025 12:52
- **AMORE MIO 2 + PACIFICA**: 13/05/2025 12:04
- **ANNASTAR + TT ANNASTAR**: 13/05/2025 12:52

#### **Bottom Status**
- **Rows count**: "Rows: 175" (total fleet count)

### Business Value
This view provides immediate access to all fleet configurations, showing the complex vessel groupings that are common in marine insurance. Fleet names typically combine multiple vessel names with "+" separators, indicating vessels that are insured or managed together as a single portfolio.

---

## 2. Fleet Views and Filtering

![Fleet Views](../images/fleet_main_page_filter.png)

### What You See
The fleet view selector allows you to organize and filter fleet data using specialized views for different operational needs.

### Exact View Options Available:

#### **Search and Filter**
- **Search views**: Text input field for finding specific fleet views

#### **Available Views (Complete List)**
- **Fleets actifs** (currently selected - marked with checkmark and "Default" label)
- **Fleets inactifs**: Inactive or closed fleet records

#### **View Management Options**
- **Manage and share views**: Advanced view configuration and sharing capabilities

#### **Fleet Selection Interface**
The filter view shows individual fleet components with checkboxes for selection:
- **ADIR + ALL ABOUT U**: Multi-vessel fleet combination
- **ADORA + ADORAKI**: Two-vessel fleet pairing
- **AD-VANTAGE + HUCKLEBERRY + MOBY + OMAHA**: Four-vessel fleet grouping
- **AFRICA I + OCEAN PARADISE + SEDATION + TALIA**: Four-vessel fleet combination
- **AIFER + CLELIA III**: Two-vessel fleet pairing
- **ALAMSHAR + MAY FLOWERS + POLE POLE + SHERGAR + VALYRA + ZARKAVA**: Six-vessel fleet grouping
- **ALEGRIA + LISA**: Two-vessel fleet pairing
- **ALLURE + SPLENDIDO**: Two-vessel fleet combination
- **ALMAX + ALMAX SHADOW**: Related vessel fleet (main vessel + support vessel)
- **ALPHA WAVES & REEL LOVE**: Two-vessel fleet with "&" connector

### Business Value
Fleet filtering capabilities enable marine insurance professionals to:
- **Organize vessel portfolios** by ownership or management structure
- **Track multi-vessel insurance policies** efficiently
- **Manage complex fleet relationships** across different vessel types
- **Filter by fleet status** (active vs. inactive) for operational focus

---

## 3. Fleet Detail View - Fleet Information

![Fleet Details](../images/fleet_details_page.png)

### What You See
The detailed view for "ACALA + CILA" fleet showing comprehensive fleet information, vessel composition, and management details.

### Exact Screen Elements:

#### **Header Information**
- **Fleet Name**: "ACALA + CILA - Saved"
- **Record Type**: "Fleet" designation
- **Tab Navigation**: General (active), CRM Documents, Related
- **Toolbar**: Back, Save, Save & Close, New, Deactivate, Delete, Refresh, Check Access, Assign, Flow, Word Templates, Run Report options

#### **Fleet Information Section**
- **Fleet Name**: "ACALA + CILA"
- **Fleet Owner**: "---" (empty field with lookup capability)
- **data_origins**: "steamship" (dropdown selection)
- **Device**: Field with lookup functionality
- **Fleet Value**: "€0.00" (monetary field)
- **Last updated**: "19/11/2025 23:28"

#### **Fleet Composition Grid**
**Column Headers:**
- **Name**: Vessel names within the fleet
- **Owning Company**: Company ownership information
- **Boat Value**: Individual vessel values
- **Port of Mooring**: Home port locations
- **IMO Number**: International Maritime Organization numbers
- **Owner**: Vessel owner details

**Fleet Vessels (Exact Data):**
- **ACALA**: 
  - Owning Company: "Mossam Yachts Ltd."
  - Boat Value: "€0.00"
  - IMO Number: "9937506"
  - Owner: "Gamma App" (Proprietaire)
- **CILA**:
  - Owning Company: "Mossam Yachts Ltd."
  - Boat Value: "€0.00"
  - IMO Number: "0"
  - Owner: "Gamma App"

#### **Fleet Management Tools**
- **New boat**: Add vessels to the fleet
- **Label text**: Fleet labeling functionality
- **Refresh**: Update fleet information
- **Flow**: Workflow automation
- **Filter by keyword**: Search within fleet vessels

#### **Bottom Status**
- **Rows count**: "Rows: 2" (vessels in this fleet)

### Business Value
The fleet detail view provides comprehensive oversight of vessel portfolios, enabling insurance professionals to:
- **Track total fleet value** for insurance calculations
- **Monitor vessel ownership structures** within fleets
- **Manage port and location information** for all fleet vessels
- **Maintain IMO compliance** with international maritime standards
- **Coordinate fleet-wide insurance policies** and claims

---

## 4. Fleet Document Management

![Fleet Documents](../images/fleet_documents.png)

### What You See
The CRM Documents tab for the "ACALA + CILA" fleet showing document management capabilities for fleet-level documentation.

### Exact Screen Elements:

#### **Header Information**
- **Fleet Name**: "ACALA + CILA - Saved"
- **Tab Navigation**: General, **CRM Documents** (active), Related
- **Document Management Toolbar**: Save, Save & Close, New, Deactivate, Delete, Refresh, Check Access, Assign, Flow, Word Templates, Run Report

#### **Document Management Interface**
- **New CRM Document**: Create new fleet-related documents
- **Refresh**: Update document list
- **Flow**: Document workflow automation

#### **Document Grid Columns**
- **Name**: Document titles and filenames
- **Document Type**: Classification of document types
- **Regarding**: Related entity or purpose
- **Date de validité**: Document validity/expiration dates
- **Created On**: Document creation timestamps

#### **Current Status**
- **Empty State**: "We didn't find anything to show here"
- **Rows count**: "Rows: 0" (no documents currently stored)

### Business Value
Fleet document management enables:
- **Centralized fleet documentation** storage and organization
- **Document validity tracking** for compliance and renewal management
- **Fleet-wide policy documentation** management
- **Regulatory compliance** document storage for maritime authorities
- **Insurance certificate management** at the fleet level

---

## Fleet Management Integration with Marine Operations

### Automated Fleet Processing
The GAMMA CRM system includes sophisticated fleet management automation designed for marine insurance operations:

#### **Fleet-Boat Association Management**
- **Automatic Boat Relationship Creation**: When fleets are associated with opportunities, the system automatically retrieves and associates all related boats within the fleet
- **Marine Type Processing**: System distinguishes between individual boats (907410000) and fleets (907410001) for proper association handling
- **Dynamic Fleet Composition**: Fleet membership can be updated, and associated opportunities automatically reflect the changes

#### **Fleet Exchange and Boat Creation**
- **Fleet-Related Boat Exchange**: System creates boat exchange records for all vessels within a fleet when fleet-level transactions occur
- **Bulk Boat Processing**: Operations performed on fleets automatically cascade to all constituent vessels
- **Fleet Hierarchy Management**: System maintains parent-child relationships between fleets and individual boats

### Fleet Business Process Integration

#### **Opportunity and Fleet Association**
1. **Marine Type Selection**: User selects fleet option (907410001) on opportunity
2. **Fleet Lookup**: System provides fleet selection from active fleet records
3. **Automatic Boat Association**: System retrieves all boats within the selected fleet
4. **Relationship Creation**: All fleet boats are automatically associated with the opportunity
5. **Policy Integration**: Fleet-level policies cover all associated vessels

#### **Fleet Insurance Processing**
1. **Fleet Policy Creation**: Insurance policies can cover entire fleets or individual vessels
2. **Premium Calculation**: System calculates premiums based on total fleet value and individual vessel risks
3. **Claims Management**: Claims can be processed at fleet level or individual vessel level
4. **Document Generation**: Fleet-wide certificates and policies are automatically generated

### Fleet Data Management Features

#### **Fleet Composition Tracking**
- **Vessel Inventory**: Complete listing of all boats within each fleet
- **Ownership Structure**: Detailed ownership information for each vessel in the fleet
- **Value Aggregation**: Total fleet value calculation from individual vessel values
- **Port Management**: Tracking of home ports and current locations for all fleet vessels

#### **Fleet Status Management**
- **Active/Inactive Status**: Fleet lifecycle management with status tracking
- **Fleet Modifications**: Adding or removing vessels from existing fleets
- **Ownership Changes**: Processing ownership transfers at fleet or individual vessel level
- **Compliance Monitoring**: Ensuring all fleet vessels maintain required documentation and certifications

#### **Integration with External Systems**
- **IMO Number Tracking**: International Maritime Organization number management for regulatory compliance
- **Port Authority Integration**: Coordination with port management systems for fleet movements
- **Insurance Carrier Integration**: Fleet data synchronization with insurance underwriters
- **Maritime Registry Compliance**: Maintaining compliance with various maritime registries

### Fleet Operational Workflows

#### **Fleet Creation Process**
1. **Fleet Definition**: Create fleet record with descriptive name combining vessel names
2. **Vessel Assignment**: Associate individual boats with the fleet record
3. **Ownership Verification**: Confirm ownership structures for all fleet vessels
4. **Value Assessment**: Establish individual and total fleet values for insurance purposes
5. **Documentation Setup**: Create fleet-level document repository for policies and certificates

#### **Fleet Maintenance Operations**
1. **Regular Fleet Reviews**: Periodic verification of fleet composition and status
2. **Value Updates**: Regular reassessment of individual vessel and total fleet values
3. **Documentation Management**: Maintaining current certificates, policies, and compliance documents
4. **Relationship Monitoring**: Ensuring accurate relationships between fleets, boats, accounts, and policies

---

## Navigation Tips for Fleet Management

### Quick Navigation:
1. **Use fleet status filters** to focus on active vs. inactive fleets
2. **Search by vessel names** within fleet names to find specific combinations
3. **Filter by creation date** to find recently established fleets
4. **Use fleet value sorting** to prioritize high-value fleet portfolios

### Best Practices:
1. **Maintain descriptive fleet names** that clearly indicate constituent vessels
2. **Regular fleet composition reviews** to ensure accuracy
3. **Keep fleet values current** for accurate insurance calculations
4. **Document fleet changes** thoroughly for audit and compliance purposes

### Efficiency Tips:
1. **Use fleet-level operations** when possible to process multiple vessels simultaneously
2. **Leverage automatic boat association** in opportunities to save time
3. **Maintain fleet document repositories** for centralized policy management
4. **Regular fleet status updates** to maintain operational accuracy

---

## Fleet Compliance and Regulatory Management

### Maritime Compliance
- **IMO Number Tracking**: Ensuring all fleet vessels maintain proper IMO identification
- **Flag State Compliance**: Managing regulatory requirements across different maritime jurisdictions
- **Port State Control**: Maintaining documentation for port authority inspections
- **Classification Society Requirements**: Ensuring compliance with maritime classification standards

### Insurance Regulatory Compliance
- **Fleet Policy Coordination**: Managing insurance requirements across multiple vessels and jurisdictions
- **Premium Allocation**: Proper distribution of insurance costs across fleet vessels
- **Claims Coordination**: Managing fleet-wide claims and individual vessel incidents
- **Certificate Management**: Maintaining current insurance certificates for all fleet vessels

---

## Summary

The Fleet Management module in GAMMA Marine Insurance CRM provides comprehensive fleet oversight capabilities specifically designed for marine insurance operations. With automated boat association, sophisticated fleet composition tracking, and integrated document management, the system enables efficient management of complex vessel portfolios.

The system's automation capabilities, including automatic boat-fleet associations and fleet-level processing, streamline operations while maintaining the detailed vessel-level information required for marine insurance underwriting, policy management, and claims processing. Fleet management integrates seamlessly with opportunities, policies, and claims to provide complete portfolio oversight for marine insurance professionals.
