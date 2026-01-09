# Order Management - Business User Guide

## Overview

This guide explains how to work with orders in the GAMMA Marine Insurance CRM system. The order management module represents active marine insurance policies that have been bound and are providing coverage. Orders are created from accepted quotes and represent the final stage of the sales process where insurance coverage becomes active.

Based on the system architecture, orders maintain the complete structure from opportunities and quotes, including all 8 core entities: Territories (Zone Géographique), Coverage Amounts (Capitaux), Deductibles, Premium Elements, Co-Assured parties, Securities, Reinsurance (Rétrocessions), and Commissions. This ensures complete policy information is preserved throughout the lifecycle.

---

## 1. Order List View - Main Dashboard

![Order List View](../images/order_list.png)

### What You See
The order list displays a comprehensive view of all active marine insurance policies with detailed tracking information in a tabular format.

### Exact Screen Elements:

#### **Top Navigation Bar**
- **Dynamics 365** and **GAMMA CRM** branding
- **Search bar** in the center for quick order lookup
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
  - **Orders**: Current active view (active policies)
  - **Claims**: Claims processing

#### **Main Content Area**
- **View Title**: "My Active Orders" with dropdown selector
- **Toolbar**: New, Delete, Refresh, Export to Excel, Email a Link, Flow options
- **List Controls**: Edit columns, Edit filters, Filter by keyword

#### **Order List Columns (Exact)**
- **Order Number**: System-generated policy reference
- **Name**: Policy description and client reference
- **Account**: Insured client company names
- **Total Amount**: Policy premium value
- **Status**: Current policy status (Active, Pending, Cancelled)
- **Owner**: Account manager or broker assigned

#### **Visible Order Examples**
- Active marine insurance policies with policy numbers
- Client information and premium amounts
- Policy status and effective dates
- Account manager assignments

### Business Value
This view provides instant access to your entire active policy portfolio, enabling efficient management of marine insurance policies and tracking of policy performance, renewals, and client relationships.

---

## 2. Order Detail View - General Information

![Order General](../images/order_details_1.png)

### What You See
The order detail page showing comprehensive marine insurance policy information with complete coverage details and policy management features.

### Exact Screen Elements:

#### **Top Header Bar**
- **Navigation**: Back arrow, Save, Save & Close, New, Delete, Refresh, Check Access
- **Order Icon**: Policy identifier symbol
- **Order Name**: Policy reference and description
- **Record Type**: "Order > Order"
- **Key Metrics**: Total Amount, Policy Status, Effective dates
- **Gamma App**: Dropdown selector in top right

#### **Tab Navigation**
- **General** (currently active)
- **Zone Géographique**: Geographic coverage areas
- **Capitaux**: Coverage amounts and values
- **Deductibles**: Deductible structures
- **Éléments de prime**: Premium elements and products
- **Co Assured**: Additional insured parties
- **Sécurités**: Risk distribution and securities
- **Commissions**: Broker compensation
- **Rétrocessions**: Reinsurance arrangements
- **Related**: Related records and activities

#### **Left Panel - Order Information**
- **ORDER INFORMATION** section header
- **Order Number**: System-generated policy reference
- **Policy Number**: External policy reference
- **Currency**: Policy currency
- **Effective From**: Policy start date
- **Effective To**: Policy end date
- **Status**: Policy status (Active, Suspended, Cancelled)
- **Renewal Date**: Next renewal date

#### **Center Panel - Policy Details**
- **Name**: Policy description and reference
- **Account**: Insured client lookup and information
- **Quote**: Source quote reference
- **Opportunity**: Original opportunity reference
- **Total Amount**: Total policy premium
- **Tax Amount**: Applicable taxes and fees
- **Total Amount (Base)**: Base currency equivalent

#### **Right Panel - Policy Management**
- **Timeline** section with policy activity tracking
- **Premium Schedule**: Payment schedules and installments
- **Certificate Status**: Policy certificate information
- **Renewal Planning**: Upcoming renewal activities

### Business Value
This comprehensive view provides everything needed to manage an active marine insurance policy, including coverage details, premium management, and renewal planning.

#### **Policy Timeline and Activity Management**
The timeline section within the General tab tracks all policy-related activities throughout the policy lifecycle:

**Timeline Features:**
- **Policy Activation**: Binding and coverage commencement
- **Premium Payments**: Payment processing and tracking
- **Policy Changes**: Endorsements and modifications
- **Claims Activity**: Claims reporting and processing
- **Renewal Activities**: Renewal discussions and processing

**Activity Types:**
- **Binding Activities**: Policy activation and certificate issuance
- **Premium Management**: Payment processing and collections
- **Policy Modifications**: Endorsements and coverage changes
- **Claims Processing**: Claims reporting and settlement activities
- **Client Communications**: Service interactions and correspondence

#### **Policy Modification and Endorsements**
The policy modification functionality manages changes to active policies:

**Modification Features:**
- **Coverage Changes**: Adjust coverage limits and terms
- **Premium Adjustments**: Recalculate premiums for changes
- **Endorsement Processing**: Formal policy amendments
- **Approval Workflows**: Underwriter approval for modifications

**Modification Types:**
- **Coverage Adjustments**: Changes to limits and deductibles
- **Geographic Extensions**: Additional navigation areas
- **Vessel Modifications**: Changes to insured vessels
- **Co-Assured Changes**: Add or remove insured parties

#### **Renewal Management**
The renewal management process handles policy continuation and updates:

**Renewal Features:**
- **Renewal Planning**: Advance renewal preparation
- **Market Review**: Insurance market evaluation
- **Premium Updates**: Pricing adjustments for renewal
- **Client Negotiations**: Renewal terms discussions

**Renewal Components:**
- **Coverage Review**: Assess current coverage adequacy
- **Claims Analysis**: Review claims history impact
- **Market Conditions**: Evaluate current market pricing
- **Client Satisfaction**: Service quality assessment

---

## 3. Geographic Coverage Management - Zone Géographique

![Geographic Coverage](../images/order_details_2.png)

### What You See
The Zone Géographique tab manages all active geographic coverage areas and navigation restrictions for the marine insurance policy.

### Exact Screen Elements:

#### **Header Information**
- **Order**: Policy reference and description
- **Tab Navigation**: General, **Zone Géographique** (active), Capitaux, Deductibles, etc.
- **Key Metrics**: Total Amount, Status, Policy dates

#### **Geographic Coverage Grid**
- **Active Coverage Areas**: Current navigation zones covered
- **Coverage Modifications**: Add or modify coverage areas
- **Seasonal Adjustments**: Time-based coverage changes
- **Restriction Management**: Update navigation limitations

#### **Coverage Information Fields**
- **Navigation Areas**: Specific regions and waters covered
- **Territorial Limits**: Country and regional boundaries
- **Seasonal Restrictions**: Time-based coverage limitations
- **Port Restrictions**: Specific harbor and marina limitations
- **Emergency Extensions**: Temporary coverage expansions

### Business Value
Geographic coverage management for active policies ensures:
- **Coverage Compliance**: Vessel operations within covered areas
- **Claims Validity**: Proper coverage verification for incidents
- **Risk Management**: Monitoring of navigation patterns
- **Premium Accuracy**: Geographic risk factors properly applied

---

## 4. Coverage Amounts Management - Capitaux

![Coverage Amounts](../images/order_details_3.png)

### What You See
The Capitaux tab displays all active insurance coverage amounts and values for the marine insurance policy.

### Exact Screen Elements:

#### **Coverage Structure Grid**
- **Active Coverage Types**: Current coverage categories and limits
- **Coverage Modifications**: Adjust coverage amounts
- **Valuation Updates**: Update insured values
- **Coverage Extensions**: Add additional coverage types

#### **Coverage Types Available**
- **Hull Value**: Current vessel replacement value
- **Equipment Coverage**: Electronics and safety equipment values
- **Personal Effects**: Crew and passenger belongings coverage
- **Third Party Liability**: Damage to other vessels/property limits
- **Environmental Coverage**: Pollution and cleanup cost limits
- **Cargo Coverage**: Commercial cargo protection (if applicable)

### Business Value
Coverage amount management for active policies ensures:
- **Adequate Protection**: Proper coverage limits for current values
- **Claims Processing**: Clear coverage limits for settlements
- **Premium Accuracy**: Correct pricing based on coverage amounts
- **Risk Management**: Appropriate coverage for vessel operations

---

## 5. Deductible Structure Management

![Deductibles](../images/order_details_4.png)

### What You See
The Deductibles tab manages all active deductible structures and self-insured retention amounts for the policy.

### Exact Screen Elements:

#### **Deductible Configuration**
- **Active Deductibles**: Current deductible structures
- **Deductible Modifications**: Adjust deductible amounts
- **Claims Impact**: Deductible application tracking
- **Aggregate Tracking**: Annual deductible accumulation

#### **Deductible Categories**
- **Per Incident Deductibles**: Amount per individual claim
- **Annual Aggregate**: Maximum yearly deductible exposure
- **Percentage-Based**: Deductibles as percentage of coverage
- **Vessel-Specific**: Different deductibles per boat in fleet
- **Coverage-Specific**: Varying deductibles by insurance type

### Business Value
Deductible management for active policies helps:
- **Claims Processing**: Clear deductible application rules
- **Cost Management**: Proper cost-sharing with insured
- **Risk Retention**: Appropriate self-insurance levels
- **Premium Impact**: Understanding of deductible effects on pricing

---

## 6. Premium Elements and Products

![Premium Elements](../images/order_details_5.png)

### What You See
The Éléments de prime tab manages all premium components and insurance products for the active policy.

### Exact Screen Elements:

#### **Premium Product Grid**
- **Active Products**: Current insurance products and coverages
- **Premium Breakdown**: Detailed premium components
- **Payment Schedule**: Premium payment installments
- **Tax Calculations**: Current tax components and amounts

#### **Premium Components**
- **Base Premium**: Core insurance cost
- **Risk Adjustments**: Vessel type, age, usage factors
- **Geographic Factors**: Navigation area risk multipliers
- **Experience Modifiers**: Claims history adjustments
- **Taxes and Fees**: Regulatory charges and broker fees
- **Installment Charges**: Payment plan fees (if applicable)

### Business Value
Premium element management for active policies ensures:
- **Payment Processing**: Accurate premium collection and allocation
- **Financial Reporting**: Proper revenue recognition and tracking
- **Audit Compliance**: Complete premium documentation
- **Renewal Preparation**: Historical premium analysis for renewals

---

## 7. Co-Assured Parties Management

![Co-Assured](../images/order_details_6.png)

### What You See
The Co Assured tab manages all additional insured parties and complex ownership structures for the active policy.

### Exact Screen Elements:

#### **Co-Assured Grid**
- **Active Parties**: Current additional insured parties
- **Party Modifications**: Add or remove insured parties
- **Interest Verification**: Confirm insurable interests
- **Certificate Requirements**: Manage certificate of insurance needs

#### **Relationship Types**
- **Primary Assured**: Main policy holder
- **Joint Assured**: Co-owners with equal rights
- **Additional Insured**: Parties with insurable interest
- **Lessors/Lessees**: Active leasing arrangements
- **Beneficial Owners**: Trust and corporate structures
- **Operators**: Current management companies

### Business Value
Co-assured management for active policies provides:
- **Claims Protection**: All interested parties properly covered
- **Legal Compliance**: Current insurable interest documentation
- **Certificate Management**: Proper proof of insurance for all parties
- **Relationship Tracking**: Complete stakeholder management

---

## 8. Risk Distribution and Securities

![Securities](../images/order_details_7.png)

### What You See
The Sécurités tab manages active insurance market distribution and risk sharing arrangements for the policy.

### Exact Screen Elements:

#### **Securities Grid**
- **Active Markets**: Current insurer participations
- **Market Performance**: Insurer relationship tracking
- **Premium Distribution**: How premiums are allocated
- **Claims Authority**: Insurer responsibilities for claims

#### **Market Structure**
- **Lead Insurer**: Primary insurance company
- **Following Markets**: Additional insurers sharing risk
- **Quota Share**: Proportional risk sharing percentages
- **Surplus Lines**: Excess capacity arrangements
- **Market Changes**: Updates to insurer participations

### Business Value
Securities management for active policies enables:
- **Claims Coordination**: Proper insurer notification and involvement
- **Market Relationships**: Maintain insurer partnerships
- **Premium Allocation**: Accurate distribution to markets
- **Performance Tracking**: Monitor market performance and service

---

## 9. Commission Structure Management

![Commissions](../images/order_details_8.png)

### What You See
The Commissions tab manages all broker compensation and commission structures for the active policy.

### Exact Screen Elements:

#### **Commission Grid**
- **Active Commissions**: Current commission arrangements
- **Payment Processing**: Commission payment tracking
- **Performance Tracking**: Commission performance metrics
- **Renewal Commissions**: Ongoing compensation structures

#### **Commission Categories**
- **Brokerage Rates**: Standard commission percentages
- **Placement Fees**: Market placement compensation
- **Renewal Commissions**: Ongoing policy maintenance fees
- **Claims Handling Fees**: Claims management compensation
- **Performance Bonuses**: Results-based additional compensation

### Business Value
Commission management for active policies ensures:
- **Payment Processing**: Accurate broker compensation
- **Relationship Management**: Maintain broker partnerships
- **Financial Control**: Proper commission tracking and reporting
- **Performance Incentives**: Appropriate service level compensation

---

## 10. Reinsurance Arrangements - Rétrocessions

![Reinsurance](../images/order_details_9.png)

### What You See
The Rétrocessions tab manages all active reinsurance arrangements and risk transfer mechanisms for the policy.

### Exact Screen Elements:

#### **Reinsurance Grid**
- **Active Arrangements**: Current reinsurance participations
- **Reinsurer Performance**: Reinsurance relationship tracking
- **Claims Coordination**: Reinsurer involvement in claims
- **Financial Settlements**: Reinsurance premium and claims settlements

#### **Reinsurance Types**
- **Quota Share**: Proportional reinsurance sharing
- **Surplus Treaties**: Excess coverage arrangements
- **Facultative Reinsurance**: Case-by-case coverage
- **Stop Loss**: Aggregate claims protection
- **Catastrophe Coverage**: Major event protection

### Business Value
Reinsurance management for active policies provides:
- **Risk Management**: Active risk transfer monitoring
- **Claims Support**: Reinsurer involvement in large claims
- **Financial Stability**: Protection against catastrophic losses
- **Market Relationships**: Maintain reinsurance partnerships

---

## 11. Policy Administration and Services

![Policy Administration](../images/order_details_10.png)

### What You See
The policy administration interface managing all ongoing policy services and administrative functions.

### Exact Screen Elements:

#### **Administrative Functions**
- **Policy Modifications**: Process endorsements and changes
- **Certificate Issuance**: Generate certificates of insurance
- **Premium Processing**: Handle premium payments and adjustments
- **Renewal Management**: Prepare and process policy renewals

#### **Service Features**
- **Client Portal Access**: Online policy information access
- **Document Management**: Policy documents and correspondence
- **Claims Reporting**: Streamlined claims notification process
- **Emergency Services**: 24/7 claims and assistance contact

### Business Value
Policy administration provides:
- **Efficient Service**: Streamlined policy management processes
- **Client Satisfaction**: Responsive service delivery
- **Compliance Management**: Proper regulatory compliance
- **Risk Management**: Proactive policy monitoring and management

---

## 12. Document Management and Certificates

![Documents](../images/order_details_11.png)

### What You See
The document management system for all policy-related documentation and certificate management.

### Exact Screen Elements:

#### **Document Types**
- **Policy Documents**: Insurance contracts and policy wording
- **Certificates**: Certificates of insurance for various parties
- **Endorsements**: Policy modifications and amendments
- **Correspondence**: Client communications and service records
- **Claims Documents**: Claims-related documentation

#### **Document Features**
- **Automated Generation**: System-generated policy documents
- **Version Control**: Track document revisions and updates
- **Digital Distribution**: Electronic document delivery
- **Secure Storage**: Protected document repository
- **Audit Trail**: Complete document history tracking

### Business Value
Document management for active policies provides:
- **Compliance**: Proper policy documentation and record keeping
- **Service Efficiency**: Rapid document generation and distribution
- **Legal Protection**: Complete documentation for legal requirements
- **Client Service**: Professional document presentation and delivery

---

## 13. Claims Integration and Management

![Claims Integration](../images/order_details_12.png)

### What You See
The claims integration interface showing the connection between active policies and claims processing.

### Exact Screen Elements:

#### **Claims Information**
- **Active Claims**: Current claims against the policy
- **Claims History**: Historical claims and settlements
- **Coverage Verification**: Automatic coverage validation for claims
- **Deductible Application**: Automatic deductible calculations

#### **Claims Processing Features**
- **First Notice of Loss**: Streamlined claims reporting
- **Coverage Analysis**: Automatic coverage determination
- **Reserve Management**: Claims reserve tracking and management
- **Settlement Processing**: Claims payment processing and tracking

### Business Value
Claims integration provides:
- **Rapid Response**: Quick claims processing and service
- **Accurate Coverage**: Proper coverage verification and application
- **Cost Control**: Effective claims management and cost containment
- **Client Service**: Professional claims handling and communication

---

## Navigation Tips for Users

### Quick Navigation:
1. **Use the search bar** to find policies quickly by number or client
2. **Filter by status** to focus on active, pending, or renewal policies
3. **Use different views** to organize your policy portfolio
4. **Check the timeline** for recent policy activity and service requests

### Best Practices:
1. **Keep policy information updated** for accurate service delivery
2. **Monitor renewal dates** for proactive renewal management
3. **Document all client interactions** and service activities
4. **Regular policy reviews** to ensure continued adequacy of coverage

### Efficiency Tips:
1. **Use automated processes** for routine policy administration
2. **Leverage document templates** for consistent service delivery
3. **Monitor claims activity** for risk management insights
4. **Maintain regular client contact** for relationship management

---

## Summary

The Order Management module provides a comprehensive platform for managing active marine insurance policies throughout their lifecycle. From policy binding through renewal or cancellation, this system ensures professional policy administration, accurate premium management, and superior client service.

The sophisticated tab structure organizes complex marine insurance policy information into logical sections, making it easy to manage all aspects of active policies while maintaining complete records and ensuring regulatory compliance. The integration with claims processing and renewal management provides a complete policy lifecycle management solution for marine insurance professionals.
