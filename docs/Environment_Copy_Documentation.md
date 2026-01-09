# Environment Creation and Copy Process Documentation

## 1. Create a New Environment in Power Platform Admin Center
1. Go to **Power Platform Admin Center** using the URL https://admin.powerplatform.microsoft.com/.
2. Click on **Manage** and then navigate to **Environments** from the left menu.
3. Click **+ New**.

![Power Platform Admin Center Dashboard](../docs/images/power_platform_admin_center.png)

4. Enter the Environment Name (e.g., *Partial*).
5. Select **Region**.
6. Choose **Type** → *Sandbox*.
7. Enable **Dataverse**.
8. Select **Language**.
9. Select **Currency**.
10. Select **Security group**.
11. Set **Enable Dynamics 365 apps** to YES.
12. Click **Save**.

![Environment Creation Step1](../docs/images/env-creation1.png)

![Environment Creation Step2](../docs/images/env-creation2.png)

---

## 2. Copy an Existing Environment (Gamma → Partial)
1. Select the source environment (**Gamma – Production**) by clicking on the 3 dots.
2. Click the **Copy** button from the popup menu.

![Environment Copy Step1](../docs/images/env-copy1.png)

4. Choose **Everything** to copy (includes data + customizations).
5. Select the target environment (**Partial – Sandbox**).
6. Select **Security group**.
7. Confirm and complete the copy.

![Environment Copy Step2](../docs/images/env-copy2.png)

### Important Notes
- All Power Automate flows in the copied environment are **turned OFF** by default.
- Flow URLs **change** after copy.
- Make sure to update all references to flow URLs in CRM plugins, JavaScript, or integrations.

---

## 3. Turn On All Power Automate Flows After Copy
1. Go to **Power Automate**.
2. Switch to environment **Partial**.
3. Open **Solutions** or select **My flows**.
4. For each flow:
   - Open the flow.
   - Click **Turn On**.
5. Validate all connections and re-authenticate where required.

---

## 4. Update Flow URLs in CRM
When a flow is recreated in a copied environment, its **HTTP Request Trigger URL changes**.

Steps:
1. Open each flow with HTTP trigger.
2. Copy the new endpoint URL.
3. Replace the old URL in:
   - omac_Preview_Button_Printable.js (JS Webresource)
   - omac_printAndUploadToSharePoint.js (JS Webreource)
   - omac_DragAndDropSharePointComponent.js (JS Webresources)
   - GAMMA.Xrm.plugin.DocumentManagement.UploadDocumentToSharePoint_Gamma.cs (C# Plugin)
   - OMAC.Xrm.Plugin.DocTemplateMigration.MigrateTemplateToDocLibrary_Gamma.cs (C# Plugin)

---

## 5. Using Configuration Entity (New Implementation)

### Why We Introduced the Configuration Entity
Previously, values such as:
- Client ID  
- Client Secret  
- SharePoint Site ID  
- API Keys  
- External URLs  

were **hardcoded** inside CRM logic and client-side code.  
This caused:
- Manual replacement after every environment copy  
- Risk of inconsistent configurations  
- Duplicate references in multiple files  

### Benefits of Configuration Entity
- Store all environment-specific values in a single place.
- Avoid hardcoding credentials or IDs in the code.
- No need to update multiple files after environment copy.
- Centralized and secure configuration management.

### How We Use It
1. Configuration records are created in Dataverse.
2. CRM code retrieves values using Web API or plugins.
3. Only the configuration table needs updating after a copy.

---

## Summary
- New **Partial Sandbox** environment created for dedicated client testing.
- A full copy of **Gamma (Production)** was performed.
- All flows were **manually turned on** and URLs updated.
- The **Configuration Entity** ensures maintainability and avoids manual hardcoded updates.
