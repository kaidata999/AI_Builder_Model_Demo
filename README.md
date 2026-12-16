# AI Builder Demo: Invoice Number Extraction with Document Processing
 
A quick demo of **intelligent document processing** in the Microsoft Power Platform. A custom **AI Builder document processing model** is trained to extract the **invoice number** from supplier invoices (PDF or JPEG). A **Power Automate** flow then uses the model to read new invoices and pass the extracted value on, either into **Excel** or to team members by **email**.
 
> 📄 Notes and screenshots are in the Word document in this repository.
 
---
 
## Architecture
 
```mermaid
flowchart LR
    A[Supplier invoice<br/>PDF / JPEG] --> T[Power Automate<br/>file trigger]
    T --> P[AI Builder<br/>Process documents]
    P --> V[Variable<br/>InvoiceNumber]
    V --> X[(Excel table<br/>Add a row)]
    V -.-> M[Email to team<br/>optional]
```
 
---
 
## 1. Train the AI Builder Model
 
**Path:** Power Automate → **AI hub** → **AI models** → *Extract custom information from documents* (Document Processing)
 
1. **Upload sample invoices**: at least **5** documents with the same layout (fewer than 20 is enough for a demo). They can come from your computer, **SharePoint** or **Dataverse**. More samples improve the OCR and extraction accuracy.
2. **Tag the fields** to extract. In this demo that's the **Invoice Number**.
3. **Train** the model.
4. **Quick test** it with an invoice that wasn't used for training, and check the extracted value and confidence.
5. **Publish** it, so the model can be used in **Power Automate** and **Power Apps**.
 
| Model property | Value |
|---|---|
| Model type | Document Processing (custom extraction) |
| Domain | Finance (supplier invoices) |
| Extracted field | Invoice Number |
| Input formats | PDF, JPEG |
 
---
 
## 2. Power Automate Flow
 
```
Manually trigger a flow  (file input)
        │
Process documents        (AI Builder)
        │
Initialize variable      (InvoiceNumber)
        │
Set variable             (value from the model output)
        │
Add a row into a table   (Excel Online)
```
 
| Step | Action | Configuration |
|---|---|---|
| 1 | **Trigger** | A file trigger: here, *Manually trigger a flow* with a file input. In production, use *When a file is created* in SharePoint or OneDrive, or *When a new email arrives* with an attachment. |
| 2 | **Process documents** (AI Builder) | **AI model:** the published document processing model. **Form type:** JPEG Image (or PDF). **Form:** the file content from the trigger. |
| 3 | **Initialize variable** | `InvoiceNumber` (String) |
| 4 | **Set variable** | Set it dynamically to the *Invoice Number* value from the **Process documents** output |
| 5 | **Add a row into a table** (Excel Online) | Writes the extracted invoice number, plus optional metadata such as the file name and processing date, to an Excel table |
 
Instead of (or as well as) step 5, an **Outlook → Send an email** action can tell the finance team about the extracted invoice number.
 
---
 
## Key Concepts Demonstrated
- **AI Builder document processing**: training a custom extraction model on domain-specific (finance) documents
- The model lifecycle: **upload → tag → train → test → publish**
- Calling AI models from **Power Automate** (*Process documents*)
- Working with dynamic content and **variables**
- Writing the extracted data to **Excel Online**, or sending it by **email**
 
---
 
## Possible Improvements
- Trigger automatically when invoices arrive in a SharePoint library or a shared mailbox
- Extract more fields (supplier, invoice date, total amount, due date)
- Check the **confidence score** and send low-confidence results for **human review**
- Store the results in a **SharePoint list** or **Dataverse** table instead of Excel, for a more robust data source
- Add duplicate-invoice detection before inserting a row
 
---
 
## Tech Stack
**Power Automate** · **AI Builder** (Document Processing) · **Excel Online** · **Outlook** · **SharePoint / Dataverse** (training data sources)
 
