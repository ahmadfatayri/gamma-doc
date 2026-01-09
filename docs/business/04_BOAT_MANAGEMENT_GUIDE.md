# Boat Management - Business User Guide

## Overview

This guide explains how to work with boats in the GAMMA Marine Insurance CRM system. The boat management module is the core of marine insurance operations, handling individual vessel records, specifications, ownership details, and integration with insurance policies. Boats are automatically assigned unique numbers, synchronized with owner information, and connected to opportunities, quotes, orders, and claims throughout their lifecycle.

---

## 1. Boat List View - All Boats Dashboard

![Boat List View](../images/boat_list_page.png)

### What You See
The "All Boats" view displays a comprehensive list of all vessel records with detailed information including ownership, values, and identification numbers.

### Exact Screen Elements:

#### **Main Content Area**
- **View Title**: "All Boats" with dropdown selector
- **Toolbar**: Focused view, Show Chart, New, Delete, Refresh, Omac Import, Refresh, Visualize this view, Email a Link, Flow, Run Report, Excel Templates options
- **List Controls**: Edit columns, Edit filters, Filter by keyword

#### **Boat List Columns (Exact)**
- **Name**: Vessel names and identifications
- **Owning Company**: Company ownership information
- **Boat Value**: Individual vessel insurance values
- **Port of Mooring**: Home port locations
- **IMO Number**: International Maritime Organization identification numbers
- **Owner**: Vessel owner details with user avatars

#### **Visible Boat Examples (Exact Data)**
- **NGONI**: 
  - Owning Company: "Ngoni Limited"
  - Boat Value: "€40,255,000.00"
  - IMO Number: "1013942"
  - Owner: "Gamma App"
- **ANCALLIA**: 
  - Owning Company: "CAAS ANCALLIA LTD"
  - Boat Value: "€13,500,000.00"
  - IMO Number: "1007981"
  - Owner: "Gamma App"
- **MEVIUS**: 
  - Owning Company: "Mamima Ltd"
  - Boat Value: "€24,000,000.00"
  - IMO Number: "3/7/1419"
  - Owner: "Gamma App"
- **W EXPLORER**: 
  - Owning Company: "Stichting Pleasurecraft Amst..."
  - Boat Value: "€8,000,000.00"
  - IMO Number: "0"
  - Owner: "Gamma App"
- **THUMPER**: 
  - Owning Company: "Thumper Limited"
  - Boat Value: "€15,000,000.00"
  - IMO Number: "9751887"
  - Owner: "Gamma App"
- **MRS L**: 
  - Owning Company: "Project HD SARL"
  - Boat Value: "€0.00"
  - IMO Number: "1009859"
  - Owner: "Gamma App"
- **NOMAD**: 
  - Owning Company: "Big Wednesday Nomad 1..."
  - Boat Value: "€0.00"
  - IMO Number: "0"
  - Owner: "Gamma App"
- **KOLAHA**: 
  - Owning Company: "Moonlight Shipping Ltd"
  - Boat Value: "€45,625,000.00"
  - IMO Number: "1015659"
  - Owner: "Gamma App"
- **KATARA**: 
  - Owning Company: "ASHIRG MARINE SERVICES"
  - Boat Value: "€0.00"
  - IMO Number: "9407965"
  - Owner: "Gamma App"

#### **Additional Visible Boats**
- **UM ALHOUL**: ASHIRG MARINE SERVICES, €0.00, IMO: 9509070
- **AL MIRQAB II**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **AD DUWAIWA**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **KATARA III**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **AL JIMAL**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **ZINBT**: Laad Marine WLL, €0.00, IMO: 0
- **HH LATIFAH**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **KATARA II**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **HH MIRAGE**: ASHIRG MARINE SERVICES, €0.00, IMO: 0
- **SAKIM**: ASHIRG MARINE SERVICES, €0.00, IMO: 0

#### **Bottom Status**
- **Rows count**: "Rows: 1107" (total boat count in database)

### Business Value
This comprehensive boat registry provides immediate access to the entire vessel portfolio, enabling marine insurance professionals to quickly assess fleet composition, total insured values, and vessel ownership structures for underwriting and policy management.

---

## 2. Boat Views and Filtering

![Boat Views](../images/boat_filter.png)

### What You See
The boat view selector allows you to organize and filter vessel data using specialized views for different operational and management purposes.

### Exact View Options Available:

#### **Search and Filter**
- **Search views**: Text input field for finding specific boat views

#### **Available Views (Complete List)**
- **All Boats** (currently selected - marked with checkmark and "Default" label)
- **Boats actifs**: Active vessel records only
- **Boats inactifs**: Inactive or decommissioned vessel records
- **My Boats**: Personal boat portfolio view

#### **View Management Options**
- **Manage and share views**: Advanced view configuration and sharing capabilities

#### **Boat Selection Interface**
The filter view shows individual boats with checkboxes for bulk operations:
- **THUMPER**: High-value vessel (Thumper Limited ownership)
- **MRS L**: Project vessel (Project HD SARL ownership)
- **NOMAD**: Managed vessel (Big Wednesday ownership)
- **KOLAHA**: Premium vessel (Moonlight Shipping Ltd ownership)
- **KATARA**: Service fleet vessel (ASHIRG MARINE SERVICES)
- **UM ALHOUL**: Service fleet vessel (ASHIRG MARINE SERVICES)
- **AL MIRQAB II**: Service fleet vessel (ASHIRG MARINE SERVICES)

### Business Value
Boat filtering capabilities enable marine insurance professionals to:
- **Focus on active vessels** for current policy management
- **Identify inactive boats** for policy review and potential reactivation
- **Manage personal portfolios** for account managers and brokers
- **Perform bulk operations** on selected vessel groups
- **Organize by ownership structure** for corporate fleet management

---

## 3. Boat Detail View - General Information

![Boat Details General](../images/boat_details_1.png)

### What You See
The detailed view for "NGONI" vessel showing comprehensive boat information, specifications, and management details across multiple tabs.

### Exact Screen Elements:

#### **Header Information**
- **Boat Name**: "NGONI - Saved"
- **Record Type**: "Boat" designation
- **Tab Navigation**: **General** (active), Timeline, Owners, Doc Library, CRM Documents, Opportunities, Quotes, Orders, Related
- **Toolbar**: Back, Save, Save & Close, New, Omac Update, Copy Boat, Deactivate, Delete, Refresh, Check Access, Assign, Flow, Word Templates options

#### **Boat Identification Section**
- **Owning Company**: "Ngoni Limited" (with lookup functionality)
- **data_origins**: "steamship" (dropdown selection)
- **Boat Number**: "195" (system-assigned unique identifier)

#### **Basic Information**
- **Name**: "NGONI"
- **Fleet**: "---" (fleet association field)
- **Boat Value**: "€40,255,000.00" (insurance valuation)
- **Device**: Field with lookup functionality
- **Boat Current Market Value**: "---" (current market assessment)
- **Boat Purchase Price**: "---" (original purchase information)

#### **Vessel Specifications**
- **Shipbuilder**: "Royal Huisman" (yacht builder)
- **Boat Type**: "---" (vessel classification)
- **Motor Yacht**: Checkbox field
- **Boat Model**: "2017 Royal Huisman 58.15m" (detailed model specification)
- **Boat Material or Hull**: "---" (construction material)
- **Gross Tonnage**: "594" (official tonnage measurement)
- **Year Built**: "2017" (construction year)
- **Boat Draught**: "---" (draft measurement)
- **Boat Beam**: "---" (beam width)
- **Boat Length**: "58.15" (overall length)
- **IMO Number**: "1013942" (International Maritime Organization number)
- **Boat Cruise Speed**: "---" (cruising speed specification)
- **Boat Max Design Speed**: "---" (maximum speed capability)
- **MMSI Number**: "235096087" (Maritime Mobile Service Identity)
- **Class**: Field with lookup (classification society)
- **Call Sign**: "MQNUS" (radio call sign identification)
- **Boat_Prefix_Uppercase**: Field for name prefix formatting

### Business Value
The general boat information provides essential vessel data for:
- **Insurance underwriting** with accurate valuations and specifications
- **Regulatory compliance** with IMO and MMSI numbers
- **Technical assessment** with builder, model, and specification details
- **Fleet management** with ownership and classification information

---

## 4. Boat Timeline - Activity History

![Boat Timeline](../images/boat_details_2.png)

### What You See
The Timeline tab for "NGONI" showing activity history and interactions related to the vessel.

### Exact Screen Elements:

#### **Timeline Interface**
- **Tab Navigation**: General, **Timeline** (active), Owners, Doc Library, CRM Documents, Opportunities, Quotes, Orders, Related
- **Activity Columns**: Subject, Negotiating Entity, Priority, Regarding, Completion, Value, Activity Type

#### **Activity Records (Exact Data)**
**Two identical activity entries visible:**
- **Subject**: "[activity.subject]" (system-generated activity reference)
- **Negotiating Entity**: "[activity.regarding@Entity]" (entity relationship reference)
- **Priority**: "[activity.priority]" (priority level indicator)
- **Regarding**: "[activity.regarding]" (related record reference)
- **Completion**: "[RemoteExecutionContext.Completed]" (completion status)
- **Value**: "[activity.value]" (activity value or outcome)
- **Activity Type**: "[activity.activitytype.Type]" (classification of activity)

### Business Value
The timeline functionality enables:
- **Complete audit trail** of all vessel-related activities
- **Activity tracking** for insurance and operational purposes
- **Relationship monitoring** between vessels and business processes
- **Historical reference** for claims, maintenance, and policy activities

---

## 5. Boat Ownership Management

![Boat Ownership](../images/boat_details_3.png)

### What You See
The Owners tab for "NGONI" showing boat ownership structure and management capabilities.

### Exact Screen Elements:

#### **Ownership Management Interface**
- **Tab Navigation**: General, Timeline, **Owners** (active), Doc Library, CRM Documents, Opportunities, Quotes, Orders, Related
- **Ownership Tools**: New Boat Ownership, Refresh, Flow options

#### **Ownership Grid Columns**
- **Boat**: Vessel identification
- **Boat Owner**: Individual or entity owner information
- **Share (%)**: Ownership percentage stakes
- **Created On**: Ownership record creation dates

#### **Current Status**
- **Empty State**: "We didn't find anything to show here"
- **Rows count**: "Rows: 0" (no ownership records currently configured)

### Business Value
Boat ownership management provides:
- **Ownership structure tracking** for complex vessel ownership arrangements
- **Share percentage management** for partial ownership situations
- **Legal compliance** with ownership documentation requirements
- **Insurance beneficiary management** for policy and claims purposes

---

## 6. Document Library Management

![Document Library](../images/boat_details_4.png)

### What You See
The Doc Library tab for "NGONI" showing document library management for vessel-specific documentation.

### Exact Screen Elements:

#### **Document Library Interface**
- **Tab Navigation**: General, Timeline, Owners, **Doc Library** (active), CRM Documents, Opportunities, Quotes, Orders, Related
- **Document Management**: Documents Library, Omac Library (sub-tabs)

#### **Document Library Grid**
- **Doc Library Printable** section header
- **Management Tools**: New item, Refresh, Flow, Run Report options

#### **Document Columns**
- **Document**: Document names and types
- **Doc Version**: Version control information
- **Boat / Fleet B...**: Vessel or fleet association
- **Security**: Security classification levels
- **Preview Ow...**: Preview ownership information
- **Preview Date**: Document preview dates
- **Preview SharePoint Link**: SharePoint integration links
- **Approval Status**: Document approval workflow status
- **Approval Owner**: Approval authority information
- **Approval Date**: Approval completion dates
- **PDF Owner**: PDF document ownership
- **PDF F...**: PDF file management

#### **Current Status**
- **Empty State**: "We didn't find anything to show here"
- **Rows count**: "Rows: 0" (no documents currently stored)

### Business Value
Document library management enables:
- **Centralized vessel documentation** storage and organization
- **Version control** for critical vessel documents
- **Approval workflow management** for document validation
- **SharePoint integration** for enterprise document management
- **Security classification** for sensitive vessel information

---

## 7. CRM Document Management

![CRM Documents](../images/boat_details_5.png)

### What You See
The CRM Documents tab for "NGONI" showing CRM-specific document management capabilities.

### Exact Screen Elements:

#### **CRM Document Interface**
- **Tab Navigation**: General, Timeline, Owners, Doc Library, **CRM Documents** (active), Opportunities, Quotes, Orders, Related
- **Document Management Tools**: New CRM Document, Refresh, Flow options

#### **CRM Document Grid Columns**
- **Name**: Document titles and filenames
- **Document Type**: Classification of CRM document types
- **Regarding**: Related entity or business purpose
- **Date de validité**: Document validity/expiration dates
- **Created On**: Document creation timestamps

#### **Current Status**
- **Empty State**: "We didn't find anything to show here"
- **Rows count**: "Rows: 0" (no CRM documents currently stored)

### Business Value
CRM document management provides:
- **Business document storage** for vessel-related correspondence
- **Document type classification** for organized filing
- **Validity date tracking** for compliance and renewal management
- **Integration with CRM processes** for seamless business operations

---

## 8. Boat Opportunities Integration

![Boat Opportunities](../images/boat_details_6.png)

### What You See
The Opportunities tab for "NGONI" showing all sales opportunities associated with this vessel.

### Exact Screen Elements:

#### **Opportunities Interface**
- **Tab Navigation**: General, Timeline, Owners, Doc Library, CRM Documents, **Opportunities** (active), Quotes, Orders, Related
- **Opportunity Management**: New Opportunity, Add Existing Opportunity, Refresh options

#### **Opportunities Grid Columns**
- **Topic**: Opportunity titles and descriptions
- **Potential Customer**: Prospective client information
- **Boat**: Associated vessel (NGONI in this case)
- **Fleet**: Fleet association if applicable
- **Created On**: Opportunity creation dates
- **Created By**: Opportunity creator information
- **Status**: Current opportunity status

#### **Active Opportunities (Exact Data)**
- **NGONI War Risks 2025**: 
  - Potential Customer: "Ngoni Limited"
  - Boat: "NGONI"
  - Created On: "27/09/2025 12:14"
  - Created By: "Gamma App"
  - Status: "Open"
- **Test SSC 2025**:
  - Potential Customer: "Test SSC contact"
  - Boat: "NGONI"
  - Created On: "23/10/2025 12:17"
  - Created By: "GAMMA Admin (Official)"
  - Status: "Open"

#### **Bottom Status**
- **Rows count**: "Rows: 2" (active opportunities for this vessel)

### Business Value
Opportunity integration enables:
- **Sales pipeline management** for individual vessels
- **Customer relationship tracking** specific to vessel interests
- **Revenue opportunity assessment** per vessel
- **Sales performance monitoring** by vessel portfolio

---

## 9. Boat Quotes Management

![Boat Quotes](../images/boat_details_7.png)

### What You See
The Quotes tab for "NGONI" showing all insurance quotes generated for this vessel.

### Exact Screen Elements:

#### **Quotes Interface**
- **Tab Navigation**: General, Timeline, Owners, Doc Library, CRM Documents, Opportunities, **Quotes** (active), Orders, Related
- **Quote Management**: New Quote, Add Existing Quote, Refresh options

#### **Quotes Grid Columns**
- **Name**: Quote identification and reference numbers
- **Opportunity**: Associated opportunity references
- **Status**: Quote status (Won, Draft, etc.)
- **Total amount**: Quote values and premiums
- **Potential Customer**: Client information
- **Email (Potential Custo...)**: Customer contact information
- **Created On**: Quote creation dates
- **Owner**: Quote owner/creator information

#### **Active Quotes (Exact Data)**
- **NGONI War Risks 2025**:
  - Opportunity: "NGONI War Risks 2025"
  - Status: "Won"
  - Total amount: "€4,350.00"
  - Potential Customer: "Ngoni Limited"
  - Created On: "29/09/2025 13:47"
  - Owner: "Gamma App"
- **Test SSC 2025**:
  - Opportunity: "Test SSC 2025"
  - Status: "Draft"
  - Total amount: "€7,249.00"
  - Potential Customer: "Test SSC contact"
  - Created On: "10/11/2025 14:07"
  - Owner: "GAMMA Admin"

#### **Bottom Status**
- **Rows count**: "Rows: 2" (quotes generated for this vessel)

### Business Value
Quote management provides:
- **Insurance quote tracking** for individual vessels
- **Premium calculation history** and comparison
- **Quote status monitoring** through the sales process
- **Customer quote management** with contact integration
- **Revenue tracking** from quote to policy conversion

---

## 10. Boat Orders and Policy Management

![Boat Orders](../images/boat_details_8.png)

### What You See
The Orders tab for "NGONI" showing all insurance orders and policies for this vessel.

### Exact Screen Elements:

#### **Orders Interface**
- **Tab Navigation**: General, Timeline, Owners, Doc Library, CRM Documents, Opportunities, Quotes, **Orders** (active), Related
- **Order Management**: Avenant, Add Existing Order, Refresh, Flow options

#### **Orders Grid Columns**
- **N° of Order**: Order reference numbers
- **Name**: Order identification and descriptions
- **End**: Policy end dates
- **Boat**: Associated vessel identification
- **Fleet**: Fleet association if applicable
- **Customer**: Policy holder information
- **Effective Date**: Policy effective start dates
- **Expiration Date**: Policy expiration dates
- **Status**: Current policy status
- **Invoice Account**: Billing account information

#### **Active Order (Exact Data)**
- **Order**: "7-ORD-AC-0115-10..."
- **Name**: "NGONI War Risks 2025"
- **End**: "NGONI" (vessel reference)
- **Boat**: "NGONI"
- **Customer**: "Ngoni Limited"
- **Effective Date**: "19/05/2025"
- **Expiration Date**: "18/05/2026"
- **Status**: "Active"
- **Invoice Account**: "No" (billing status)

#### **Bottom Status**
- **Rows count**: "Rows: 1" (active policy for this vessel)

### Business Value
Order and policy management enables:
- **Active policy monitoring** for individual vessels
- **Policy lifecycle management** with effective and expiration dates
- **Billing and invoicing coordination** for vessel-specific policies
- **Policy amendment processing** (Avenant functionality)
- **Compliance tracking** with active policy status monitoring

---

## Boat Management Integration with Marine Operations

### Automated Boat Processing
The GAMMA CRM system includes sophisticated boat management automation designed for marine insurance operations:

#### **Automatic Boat Numbering**
- **Sequential Numbering**: System automatically assigns unique boat numbers upon creation
- **Copy Detection**: When boats are copied (containing "(Copy)" in name), numbering is skipped to maintain original references
- **Counter Management**: System maintains accurate boat count for proper sequential numbering

#### **Boat Copying and Duplication**
- **Complete Boat Duplication**: System can create exact copies of boats with all specifications and relationships
- **Attribute Preservation**: All boat attributes are copied except system fields (ID, state, status)
- **Relationship Maintenance**: Copied boats maintain appropriate relationships while creating new unique identifiers

#### **Owner Information Synchronization**
- **Contact Integration**: Boat owner information automatically synchronizes with contact records
- **Address Population**: Owner addresses and personal information flow to boat records
- **Ownership Type Management**: System tracks different types of ownership relationships

### Boat Business Process Integration

#### **Opportunity-Boat Association**
1. **Marine Type Selection**: System determines if opportunity is for individual boat or fleet
2. **Automatic Association**: When boat is selected, all related opportunities are automatically linked
3. **Relationship Management**: System maintains many-to-many relationships between boats and opportunities
4. **Fleet Integration**: Boats can be associated with fleets for portfolio management

#### **Insurance Lifecycle Integration**
1. **Opportunity Creation**: Boats are associated with sales opportunities for new policies
2. **Quote Generation**: Insurance quotes are created with boat-specific information and valuations
3. **Policy Creation**: Orders (policies) are generated from approved quotes with boat details
4. **Claims Processing**: Claims can be filed against specific boats with full vessel information

### Boat Data Management Features

#### **Vessel Identification and Compliance**
- **IMO Number Management**: International Maritime Organization numbers for regulatory compliance
- **MMSI Integration**: Maritime Mobile Service Identity for radio and safety compliance
- **Call Sign Tracking**: Radio call sign management for communication purposes
- **Classification Society Integration**: Vessel class and certification tracking

#### **Technical Specifications**
- **Builder Information**: Shipbuilder and construction details
- **Dimensional Data**: Length, beam, draft, and tonnage specifications
- **Performance Metrics**: Speed capabilities and operational characteristics
- **Construction Details**: Materials, year built, and technical specifications

#### **Valuation and Financial Management**
- **Insurance Valuation**: Current insured values for policy calculations
- **Market Value Tracking**: Current market assessments for underwriting
- **Purchase Price History**: Original acquisition costs for reference
- **Value Appreciation**: Tracking value changes over time

### Boat Operational Workflows

#### **New Boat Registration Process**
1. **Boat Creation**: New vessel record with basic identification
2. **Automatic Numbering**: System assigns unique boat number
3. **Specification Entry**: Technical details and vessel characteristics
4. **Ownership Assignment**: Owner information and relationship establishment
5. **Compliance Setup**: IMO, MMSI, and regulatory number assignment
6. **Valuation Entry**: Insurance and market value establishment

#### **Boat Maintenance and Updates**
1. **Information Updates**: Regular updates to specifications and valuations
2. **Ownership Changes**: Processing ownership transfers and modifications
3. **Document Management**: Maintaining vessel certificates and documentation
4. **Compliance Monitoring**: Ensuring regulatory requirements are current

#### **Integration with Insurance Processes**
1. **Policy Association**: Linking boats to active insurance policies
2. **Claims Management**: Processing claims against specific vessels
3. **Premium Calculation**: Using boat values and specifications for pricing
4. **Risk Assessment**: Evaluating vessel-specific risk factors

---

## Navigation Tips for Boat Management

### Quick Navigation:
1. **Use boat status filters** to focus on active vs. inactive vessels
2. **Search by boat name or IMO number** for specific vessel lookup
3. **Filter by owning company** to manage corporate fleets
4. **Sort by boat value** to prioritize high-value vessels

### Best Practices:
1. **Maintain accurate valuations** for proper insurance coverage
2. **Keep technical specifications current** for underwriting accuracy
3. **Document ownership changes** thoroughly for legal compliance
4. **Regular compliance updates** for IMO and regulatory requirements

### Efficiency Tips:
1. **Use boat copying feature** for similar vessels to save data entry time
2. **Leverage automatic numbering** for consistent vessel identification
3. **Maintain document libraries** for centralized vessel documentation
4. **Regular data validation** to ensure accuracy across all boat records

---

## Summary

The Boat Management module in GAMMA Marine Insurance CRM provides comprehensive vessel management capabilities specifically designed for marine insurance operations. With automated boat numbering, sophisticated copying functionality, and complete integration with the insurance lifecycle from opportunities through claims, the system ensures accurate vessel data management throughout the entire insurance process.

The system's automation capabilities, including automatic numbering, owner synchronization, and relationship management, streamline operations while maintaining the detailed vessel information required for marine insurance underwriting, policy management, and regulatory compliance. Boat management serves as the foundation for all marine insurance activities, providing the essential vessel data that drives accurate pricing, appropriate coverage, and effective claims processing.
