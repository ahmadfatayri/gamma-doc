# Document Library Management (DLM)

## Overview and Functionality

This document explains how the **Document Library Management (DLM)** module works and how it integrates with related entities within **Dynamics 365**.

---

## 1. Overview

The Document Library Management (DLM) feature allows users to create and manage document records linked to specific CRM entities such as **Orders, Claims, and Opportunities**.

### Steps to Create a New DLM Record
1. Navigate to **Admin Documents**.
2. Open the **Library Documents** section.
3. Click **+ New** to create a new DLM record.

![Document Library Management](../docs/images/dlm1.png)

---

## 2. DLM Form Fields Description

When **+ New** is clicked, a new DLM form opens with the following fields:

| Field Name | Description |
|-----------|-------------|
| **Doc Name** | The name of the DLM record. |
| **Doc CRM Entity** | Option set to select the related CRM entity. This determines which entity the DLM record is associated with. |
| **Doc Generate Name** | Manually entered value provided by the client to define the generated document name. |
| **Copy Email Addresses** | Specifies the email addresses associated with this DLM record. |
| **Company List for Sending Email Apply** | Stores the list of related Account names to which the email will be sent. |
| **Type of Certificate** | Defines the certificate type (e.g., Trading Certificate, Certificate of Entry, Other). |
| **SharePoint Folder for Word** | Folder name in SharePoint where Word documents are stored. |
| **SharePoint Folder for PDF** | Folder name in SharePoint where PDF documents are stored. |
| **Direct Print** | If **Yes**, the document is generated without rich text. If **No**, rich text formatting is applied. |
| **Need Approval** | Controls whether the approval process is required. |
| **Version Link to Club** | If **Yes**, the version is copied from the related parent boat record. If **No**, all related versions are available. |
| **Link to Boat** | If **Yes**, the Boat lookup field is visible on the form; otherwise, it is hidden. |

![Document Library Management](../docs/images/dlm2.png)

---

### Additional Filtering & Guarantee Fields

| Field Name | Description |
|-----------|-------------|
| **Link to Sub Category** | Two-option field used for filtering Document lookup based on the related entity. |
| **Sub Categories** | Retrieves Product Name from the Marine Price List when enabled. |
| **Link to Guarantee** | Two-option field used in Document lookup filtering logic. |
| **Link Guarantee Level** | Multi-option set populated from Captiaux and Security entities to match guarantees. |
| **Link Guarantee Price List** | Lookup to the Price List entity related to guarantee configuration. |
| **Link Guarantee Sous Categorie** | Lookup to the Product entity used in guarantee mapping. |
| **Link Guarantee** | Text field that retrieves related guarantees from the selected product. |

![Document Library Management](../docs/images/dlm3.png)

After configuration, **Chapters** can be added to the DLM record either by creating new ones or linking existing ones.

![Document Library Management](../docs/images/dlm4.png)

---

## 3. DLM Record Creation and Plugin Execution (Version Creation)

When a new DLM record is created, a plugin is automatically triggered:

- **Project Name:** `OMAC.Xrm.Plugin.DocumentManagement`
- **Class Name:** `DocLibraryManagement`

### Plugin Behavior
- Automatically creates a default **Version** record linked to the DLM record.
- **Version Number:** `0`
- **Version Name:** `Standard`

![Document Library Management](../docs/images/dlm5.png)

---

## 4. Version Copy Functionality

In the **Version** subgrid, the **Copy** button triggers JavaScript logic:

- **JS Web Resource:** `omac_copyVersion.js`

### Copy Logic
- Creates a duplicate of the selected version.
- Appends **"_Copy"** to the version name.

![Document Library Management](../docs/images/dlm6.png)

---

## 5. Document Library Management Item

This tab displays all items related to the selected **Chapter** and **Version** of a DLM record.

- New items can be added using the **+ New Item** button in the top-right corner of the subgrid.

![Document Library Management](../docs/images/dlm7.png)

---

## 6. Doc Library (Opportunity/Quote/Order/Claim)

On **Opportunity, Quote, Order, and Claim** main forms, a **Doc Library** tab is available.

### Doc Library Tab Sections
1. **Documents Library**
2. **Clauses Library**

---

In **Documents Library** section:
- Printable documents can be generated when **Direct Print = Yes**.
- Users can manually create printable entity records and preview or print them.

![Document Library Management](../docs/images/dlm8.png)

In **Clauses Library** section:
- Printable documents can be generated when **Direct Print = NO**.
- User first create workspace for document then generate clauses and after that click on Generate to Print button to create printable entity records to preview or print document.

![Document Library Management](../docs/images/dlm9.png)

## Documents Library Section
### Doc Library Printable Subgrid

This subgrid displays printable records created:
- Via **+ New Item** button
- Through **Clauses Library** when Direct Print is set to No

When **+ New Item** is clicked, a Quick Create form opens with:
- **Document** (lookup to Doc Library)
- **Doc Version** (lookup to Doc Library Version)
- **Boat / Fleet Boat** (lookup to Boat)

![Document Library Management](../docs/images/dlm10.png)

---

### Print and Preview Buttons

Only **Print** and **Preview** buttons are available by default.

#### Preview Button
- Navigates to the selected Doc Library Printable record
- Retrieves Document and Version details
- Opens the template in a new browser tab
- Updates:
  - Preview Owner
  - Preview Date
  - Preview SharePoint Link

#### Print Button
- Retrieves related Document and Version
- Generates PDF
- Uploads document to SharePoint
- Updates:
  - PDF Owner
  - PDF Date
  - PDF Link
  - SharePoint Link

![Document Library Management](../docs/images/dlm11.png)

---

## Clauses Library Section

This section lists documents where **Direct Print = No**.

Displayed details include:
- Boat
- Document Version
- Related Chapters

![Document Library Management](../docs/images/dlm12.png)

### Actions in Clauses Library

#### Create Workspace for Doc
- Retrieves related DLM items
- Deletes existing records
- Creates fresh Doc Library Item records

#### Generate Clauses
- Processes existing Doc Library Item records
- Updates **Generated Clauses Text** based on rules

#### Generate to Print
- Evaluates **Clause Selected** field
- Creates Doc Library Printable records for selected clauses
- Displays them in the Documents Library subgrid

![Document Library Management](../docs/images/dlm13.png)

---

## Summary

The DLM module provides a structured and automated way to manage document templates, versions, clauses, previews, and printing within Dynamics 365, fully integrated with SharePoint and CRM entities.

