# Contact Management - Business User Guide

## Overview

This guide explains how to work with contacts in the GAMMA Marine Insurance CRM system. The contact management module handles individual people associated with marine insurance accounts, including boat owners, crew members, emergency contacts, and business representatives. Contacts are automatically synchronized with boat ownership data and maintain detailed personal information for insurance purposes.

---

## 1. Contact List View - All Contacts Dashboard

![Contact List View](../images/contact_page.png)

### What You See
The "All Contacts" view displays a comprehensive list of all individual contacts in the system with their key information in a tabular format.

### Exact Screen Elements:

#### **Top Navigation Bar**
- **Dynamics 365** and **GAMMA CRM** branding
- **Search bar** in the center
- **SANDBOX** environment indicator
- **User profile** and settings (top right)

#### **Left Navigation Panel**
- **Home**: Main dashboard access
- **Recent**: Recently viewed records
- **Pinned**: Bookmarked items
- **KPI**: Key performance indicators
- **Dashboards**: Analytics and reports
- **Emails**: Email management
- **Customer** (expanded section):
  - **Accounts**: Company accounts
  - **Contacts**: Individual contacts (current active view)
  - **Fleets**: Fleet management
  - **Boats**: Vessel records
- **Market process**: Business processes
- **Data Tables**: Data management
- **Admin Tables**: Administrative tables
- **Admin Documents**: Document administration
- **Admin Process**: Process administration

#### **Main Content Area**
- **View Title**: "All Contacts" with dropdown selector
- **Toolbar**: Focused view, Show Chart, New, Delete, Refresh, Visualize this view, Email a Link, Flow, Run Report, Excel Templates options
- **List Controls**: Edit columns, Edit filters, Filter by keyword

#### **Contact List Columns (Exact)**
- **Full Name**: Complete contact names
- **Email**: Primary email addresses
- **Company Name**: Associated company/account
- **Business Phone**: Primary phone numbers
- **Status**: Contact status (Active/Inactive)

#### **Visible Contact Examples**
- **ALICE MOREAU**: alice.moreau@hotmail.fr (Active)
- **Edward S Lenient**: (Active)
- **Luigi F. Pritz**: (Active)
- **Expert contact 2**: (Active)
- **expert 1**: test@expert.com, Expert Compagnie 1 (Active)
- **Nigel Plastatt**: (Active)
- **1st Officer - Yacht Maris**: 1stofficer@yacht-maris.com (Active)
- **Kevin Kapong**: (Active)
- **Elias Yousef Ghalayini**: ghalayini@hotmail.com (Active)
- **Sofia Sartakova**: (Active)
- **1st mate**: (Active)
- **Habib Oum Belaidi**: (Active)
- **Derrick Alexander Smith**: (Active)
- **Wolfgang Jahl**: (Active)
- **HH Sheikh Hamdan Bin Zayed Bin Sultan Al Nahyan**: (Active)
- **Daniel Bustos Vanegas**: (Active)
- **Diego Gunther Wismath**: (Active)
- **Surya Pandi**: (Active)
- **Bartolomeo Giangrasso**: (Active)

#### **Bottom Status**
- **Rows count**: "Rows: 108" (total contact count)

### Business Value
This view provides immediate access to all individual contacts in your marine insurance database, making it easy to find specific people, verify contact information, and manage relationships between individuals and their associated marine assets or companies.

---

## 2. Contact Views and Filtering

![Contact Views](../images/contact_filter.png)

### What You See
The contact view selector allows you to organize and filter your contact data using various specialized views for different business purposes.

### Exact View Options Available:

#### **Search and Filter**
- **Search views**: Text input field for finding specific contact views

#### **Available Views (Complete List)**
- **Active Contacts**: Currently active individual contacts
- **Active Contacts Subgrid View**: Specialized grid layout for active contacts
- **All Contacts** (currently selected - marked with checkmark)
- **ASP C1 Contacts**: Specific contact category
- **Contacts Being Followed**: Contacts you're actively tracking
- **Contacts I Follow**: Your personal followed contacts
- **Contacts Per Type**: Organized by contact classification
- **Contacts: Influenced Deals That We Won**: Sales performance tracking
- **Contacts: No Campaign Activities in Last 3 Months**: Marketing engagement tracking
- **Contacts: Responded to Campaigns in Last 6 Months**: Marketing response analysis
- **Excluded Contacts Campaigns**: Contacts excluded from marketing campaigns
- **filterLookupBoatOwnership**: Specialized filter for boat ownership contacts
- **Inactive Contacts**: Dormant or closed contact records
- **Latest**: Most recently created or updated contacts
- **My Active Contacts**: Your personal active contact portfolio
- **My Active Contacts by Relationship**: Organized by relationship type
- **My Connections**: Your network connections
- **Selected Contacts Campaigns**: Targeted campaign contacts

#### **View Management Options**
- **Set as default view**: Make a view your default
- **Manage and share views**: Advanced view configuration and sharing

#### **Sample Contacts Listed**
- **Surya Pandi**: Example contact visible in the view selector
- **Bartolomeo Giangrasso**: Another example contact

### Business Value
These specialized contact views help marine insurance professionals:
- **Focus on relevant contacts** based on their role and responsibilities
- **Track boat ownership relationships** through specialized filters
- **Manage marketing campaigns** and customer engagement
- **Monitor sales performance** and relationship development
- **Organize contacts by type** (owners, crew, emergency contacts, etc.)

---

## Contact Management Integration with Marine Assets

### Automated Contact Processing
The GAMMA CRM system includes sophisticated contact management automation specifically designed for marine insurance:

#### **Boat Ownership Contact Integration**
- **Automatic Contact Type Assignment**: When a contact becomes a boat owner, the system automatically updates their contact type to "Boat Owner" (OptionSetValue: 759540000)
- **Ownership Relationship Tracking**: The system maintains relationships between contacts and their owned vessels
- **Multi-ownership Support**: Contacts can own multiple boats with different ownership percentages

#### **Contact Information Synchronization**
- **Address Synchronization**: Contact addresses are automatically synchronized with boat registration data
- **Date of Birth Population**: Personal information is maintained for insurance compliance
- **Contact Detail Updates**: Changes to contact information automatically propagate to related boat and policy records

### Contact Types in Marine Insurance

#### **Primary Contact Classifications**
- **Boat Owner**: Individual who owns or has ownership stake in a vessel
- **Emergency Contact**: Designated contact for emergency situations
- **Crew Member**: Professional crew associated with vessels
- **Business Representative**: Corporate contacts for commercial marine operations
- **Insurance Contact**: Individuals involved in policy management and claims

#### **Contact Relationship Management**
- **Company Associations**: Contacts linked to marine insurance accounts
- **Vessel Relationships**: Direct connections to specific boats or fleets
- **Policy Connections**: Relationships to active insurance policies
- **Claims Involvement**: Contacts associated with marine insurance claims

### Business Process Integration

#### **Contact Creation Workflow**
1. **New Contact Entry**: Contact information is captured during account setup
2. **Automatic Classification**: System determines contact type based on relationship
3. **Boat Ownership Processing**: If contact owns vessels, ownership records are created
4. **Address and Personal Data**: Detailed information is populated for compliance
5. **Relationship Establishment**: Connections to accounts, boats, and policies are established

#### **Contact Update Automation**
1. **Change Detection**: System monitors contact information changes
2. **Propagation Logic**: Updates are automatically distributed to related records
3. **Compliance Maintenance**: Personal data changes trigger compliance reviews
4. **Relationship Updates**: Changes in ownership or roles update related entities

### Marine Insurance Specific Features

#### **Boat Owner Management**
- **Ownership Percentage Tracking**: System maintains exact ownership stakes
- **Multiple Vessel Ownership**: Contacts can own stakes in multiple vessels
- **Ownership Transfer Processing**: System handles ownership changes and transfers
- **Legal Compliance**: Maintains records for regulatory requirements

#### **Emergency Contact System**
- **24/7 Contact Information**: Critical contact details for emergency situations
- **Relationship Verification**: Ensures emergency contacts are properly authorized
- **Multi-language Support**: Contact information in multiple languages for international operations
- **Priority Contact Designation**: System identifies primary emergency contacts

#### **Crew and Professional Contacts**
- **Certification Tracking**: Professional qualifications and certifications
- **Vessel Assignment**: Current and historical vessel assignments
- **Contact Scheduling**: Availability and scheduling information
- **Professional Network**: Connections between crew members and operators

---

## Navigation Tips for Contact Management

### Quick Navigation:
1. **Use contact views** to filter by relationship type or status
2. **Search by name or email** to find specific individuals quickly
3. **Filter by company** to see all contacts associated with an account
4. **Use boat ownership filters** to find vessel owners specifically

### Best Practices:
1. **Keep contact information current** for emergency and compliance purposes
2. **Verify boat ownership relationships** regularly for accuracy
3. **Maintain emergency contact details** with current phone numbers and addresses
4. **Document contact roles clearly** for insurance and legal purposes

### Efficiency Tips:
1. **Use specialized views** like "filterLookupBoatOwnership" for boat-related contacts
2. **Leverage relationship tracking** to understand contact networks
3. **Monitor campaign responses** to maintain engagement
4. **Regular contact data cleanup** to maintain database quality

---

## Contact Data Quality and Compliance

### Data Validation
- **Email Format Verification**: System validates email address formats
- **Phone Number Standardization**: Consistent phone number formatting
- **Address Validation**: Geographic address verification for accuracy
- **Duplicate Detection**: System identifies and manages duplicate contacts

### Privacy and Compliance
- **Data Protection**: Personal information is protected according to regulations
- **Consent Management**: System tracks communication preferences and consent
- **Right to be Forgotten**: Processes for data removal requests
- **Audit Trail**: Complete history of contact data changes

### Integration Points
- **Account Synchronization**: Contact changes update related account information
- **Boat Registration**: Contact details sync with vessel registration data
- **Policy Management**: Contact information flows to insurance policies
- **Claims Processing**: Contact details are available during claims processing

---

## Summary

The Contact Management module in GAMMA Marine Insurance CRM provides comprehensive individual contact management specifically designed for the marine insurance industry. With automated boat ownership tracking, specialized contact types, and sophisticated relationship management, the system ensures that all personal information is accurately maintained and properly integrated with marine assets and insurance policies.

The system's automation capabilities, including automatic contact type assignment and relationship synchronization, reduce manual data entry while maintaining the detailed personal information required for marine insurance operations, emergency response, and regulatory compliance.
