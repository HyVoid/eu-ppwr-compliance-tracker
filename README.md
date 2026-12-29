# EU PPWR Packaging Compliance Checklist & Excel Template (Regulation EU 2025/40): Recycled Content, Void-Space & EU DoC Readiness Tracker

<img width="1920" height="790" alt="EU PPWR Packaging Compliance Checklist Excel Template and Interactive Workflow Demo Dashboard" src="https://github.com/user-attachments/assets/04c079b8-821c-4b40-857f-cc654a9e34f7" />

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Format](https://img.shields.io/badge/Format-Microsoft%20Excel%20(.xlsx)%20%7C%20Browser%20Demo-217346.svg)
![Regulation](https://img.shields.io/badge/Regulation-EU%20PPWR%20(EU)%202025%2F40-003399.svg)
![Tool Type](https://img.shields.io/badge/Tool-Packaging%20Compliance%20Checklist%20%26%20Tracker-2251FF.svg)

**The EU PPWR Packaging Compliance Data & Evidence Tracker is a structured Microsoft Excel compliance workbook (`.xlsx`) paired with an interactive browser workflow demo, purpose-built for Regulation (EU) 2025/40 (Packaging and Packaging Waste Regulation).** Designed for EU importers, cross-border e-commerce sellers, brand owners, packaging engineers, and regulatory teams, the Excel workbook comes pre-loaded with 23 automated compliance audit rules to organize Packaging Bills of Materials (BOM), screen supplier material declarations, check packaging empty-space (void-space) ratios and Post-Consumer Recycled (PCR) plastic targets, track 100 ppm heavy-metal and food-contact PFAS limits, manage CAPA remediation, and verify Annex VII readiness before signing an EU Declaration of Conformity (EU DoC).

> **Try the workflow:** [Open the Interactive Workflow Demo](https://hyvoid.github.io/eu-ppwr-compliance-tracker/). Explore a representative EU PPWR compliance sequence in your browser (test weight tolerances, empty-space ratio checks, and an illustrative EU DoC readiness preview). This browser trial demonstrates the problem-solving process; it does not include the full multi-SKU workbook, 23-rule audit engine, or evidence management system.
>
> **Use the Excel workbook:** [Get the Full EU PPWR Compliance Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker). Download the complete 6-sheet, zero-macro Microsoft Excel system built to manage up to **50 products, 500 packaging components, 1,000 supplier intake records, and 1,000 CAPA gaps** locally with dynamic array formulas.

---

## Browser Demo vs. Full Excel Workbook (`.xlsx`) at a Glance

This product is delivered as a single full-featured Microsoft Excel workbook (`.xlsx`), accompanied by a limited GitHub Pages browser trial experience. The browser demo lets you step through a simplified version of the compliance logic before committing to a workbook, while all complete multi-SKU tracking, automated 23-rule screening, CAPA remediation, cost roll-ups, and Annex VII indexing take place inside the Excel file.

| Capability / Component | Browser Demo (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- |
| **Role & Best For** | Limited trial experience for exploring how the compliance logic works | Complete operational compliance system for real multi-SKU portfolios |
| **Local / Offline Execution** | Runs in a web browser; test with synthetic data only (see Privacy Notice) | Runs locally in Microsoft 365 / Excel 2021–2024 with full file ownership |
| **Save & Reuse Project Data** | Illustrative session preview only; not a persistent compliance repository | Save, version, and reuse across product lines and audit cycles |
| **Packaging BOM & Supplier Intake** | Simplified single-item / bounded sample inputs | Full relational registers for up to **50 SKUs, 500 components, and 1,000 intake rows** |
| **23 Built-In PPWR Audit Rules** | Representative threshold & void-space checks only | All **23 automated rules** across weights, void space, PCR, heavy metals, and PFAS |
| **Dual-State Evidence Verification** | Conceptual workflow preview | Dedicated automated formula columns separated from manual expert review columns (`I:L`) |
| **CAPA Action Log & Cost Roll-Up** | — | Full **CAPA tracker** (up to 1,000 gaps) with owners, SLAs, lab quotes, and DoC blockers |
| **Annex VII & EU DoC Stage-Gate Dashboard** | Illustrative readiness preview | Automated SKU-level **3-gate readiness dashboard** and prioritized gap queue |
| **Access** | [Open Browser Trial Experience](https://hyvoid.github.io/eu-ppwr-compliance-tracker/) | [Get the Excel Workbook](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker) |

---

## What It Helps You Track

Complying with **Regulation (EU) 2025/40 (EU PPWR)** requires connecting raw factory packaging specifications to verified laboratory proof and closed corrective actions. The table below maps the operational problems handled by the Excel workbook to its actual tracking structures and compliance decisions:

| EU PPWR Compliance Problem / Question | What the Excel Workbook Handles | Compliance Output or Decision Supported |
| :--- | :--- | :--- |
| **Fragmented Packaging BOMs Across Suppliers** | **Product-to-Packaging BOM Register (`02_Product_Packaging_Register`):** Links each product SKU to unique component IDs, packaging tiers (sales/primary, grouped/secondary, transport/e-commerce), material codes, and manufacturers. | Component-level traceability across every packaging layer and factory before customs or marketplace inspection. |
| **Incomplete Supplier Packaging Questionnaires** | **Standardized Manufacturer Data Intake (`03_Manufacturer_Data_Intake`):** Captures gram weights, dimensions, Post-Consumer Recycled (PCR) ratios, substance test values, Safety Data Sheet (SDS) IDs, and document references. | Immediate detection of missing mandatory fields, unmapped components, and incomplete vendor submissions. |
| **Unchecked 100 ppm Heavy Metals, PFAS & 50% Void-Space Limits** | **23 Pre-Built PPWR Audit Rules (`01_Rule_Parameter_Register` + `04_Data_Quality_Evidence_Check`):** Evaluates declared heavy metals (Pb, Cd, Hg, Cr(VI)), food-contact PFAS declarations, PCR fields, weight mass balance, and packaging empty-space ratios against configurable thresholds. | Clear pass/review flags showing which packaging components breach quantitative **Regulation (EU) 2025/40** limits. |
| **Confusing a Typed Cell with Verified Legal Proof** | **Dual-State Evidence Audit Architecture (`04_Data_Quality_Evidence_Check`):** Keeps automated formula checks physically separate from manual human reviewer sign-off columns (`I:L`) for ISO/IEC 17025 lab reports and PCR certificates. | Clear distinction between *"supplier entered a number/ID"* and *"a qualified reviewer verified the actual PDF document."* |
| **Buried Compliance Fixes & Missed Launch Dates** | **CAPA & Compliance Gap Action Log (`05_Compliance_Gap_Action_Log`):** Assigns failed checks and rejected documents to named owners with remediation tasks, SLA deadlines, and explicit **EU DoC-Blocker** flags. | Accountable remediation tracking that prevents unresolved non-conformities from stalling shipment release. |
| **Unpredictable Lab Testing & Packaging Redesign Costs** | **Compliance Cost Roll-Up (`05_Compliance_Gap_Action_Log` + `06_Compliance_Status_Doc_Index`):** Captures quoted laboratory testing fees and corrective-action expenses per packaging component and rolls them up by SKU. | Transparent visibility into remediation budget exposure before committing to re-testing or packaging redesign. |

---

## Quick Start Workflow

Follow this 4-step workflow in the Excel workbook to move from raw supplier packaging data to an audit-ready **Annex VII** and **EU DoC** readiness decision:

### Step 1: Configure EU PPWR Thresholds & Audit Baseline
Open `01_Rule_Parameter_Register` to establish your assessment date, reporting currency, exchange rate, and allowed **mass-balance weight tolerance** (for example, a 2% allowed variance between declared total assembly weight and the sum of sub-components). Review the pre-configured **Regulation (EU) 2025/40** parameters, including **100 ppm heavy metal limits**, **food-contact PFAS controls**, **2030/2040 PCR plastic targets**, and the **50% maximum empty-space (void-space) ratio**.

### Step 2: Register Your Packaging BOM & Paste Supplier Declarations
Enter your product SKUs and packaging components in `02_Product_Packaging_Register` across **primary (sales), secondary (grouped), and tertiary (transport / e-commerce)** tiers. Paste factory submissions into `03_Manufacturer_Data_Intake`, including gram weights, dimensions, material categories, PCR percentages, heavy-metal/PFAS test values, testing cost quotes, and external repository IDs for **Supplier Declarations of Compliance**, **ISO/IEC 17025 test reports**, and **SDS files**.

### Step 3: Review Automated 23-Rule Diagnostics, Verify PDFs & Log CAPAs
Inspect `04_Data_Quality_Evidence_Check` to review automated formula diagnostics for missing fields, mass-balance mismatches, void-space breaches above 50%, threshold exceedances, and unlinked evidence references. Complete the dedicated manual **Expert Evidence Review** columns (`I:L`) after checking the underlying PDF reports. Route every failed check or rejected certificate into `05_Compliance_Gap_Action_Log` with an owner, target SLA date, quoted lab or redesign cost, and **EU DoC-Blocker** flag.

### Step 4: Verify Three-Gate Annex VII & EU DoC Readiness
Open `06_Compliance_Status_Doc_Index` to review SKU-level compliance status, open blockers, testing cost exposure, and your **Annex VII** technical documentation index. Confirm that a product passes all three stage-gates—**100% data completeness**, **approved human evidence review**, and **zero open DoC-blocking CAPAs**—before signing your **EU Declaration of Conformity (EU DoC)**.

> **What you can try in the browser vs. what requires Excel:** You can use the **[Interactive Workflow Demo](https://hyvoid.github.io/eu-ppwr-compliance-tracker/)** to walk through a simplified example of Step 1 and Step 3 (testing weight tolerances, void-space ratio checks, and a sample readiness preview). Multi-SKU BOM registration, bulk supplier data intake, all 23 dynamic-array audit rules, separate human evidence review tracking, CAPA cost roll-ups, and the full Annex VII index require the **[Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker)**.

---

## The Business Logic & Methodology

### The Industry Logic Behind EU PPWR Compliance (and 4 Costly Blind Spots)

> **Core operational principle:** *In EU packaging compliance, having supplier numbers typed into a spreadsheet is not the same as holding verified legal proof—and a single unverified component can legally block an entire product's EU Declaration of Conformity.*

Organizations preparing for **Regulation (EU) 2025/40** often fail audits not because they lack spreadsheets, but because their tracking process falls into four recurring operational blind spots:

#### 1. The "Filled Cell = Accurate Data" Blind Spot
- **What happens in practice:** A supplier returns a packaging questionnaire with every cell filled in. For example, they declare that a cosmetic packaging assembly weighs **20 grams total**, then list **15 grams** for the main bottle and **3 grams** for the cap and label.
- **Why the common approach fails:** Basic checklists only test whether cells are non-blank, marking the row "Complete" without reconciling sub-component weights against declared totals.
- **The consequence:** In this example, the parts only sum to **18 grams**—leaving a **10% unexplained weight discrepancy** that compromises EPR reporting and technical file accuracy.
- **How this workbook addresses it:** `04_Data_Quality_Evidence_Check` runs automated **mass-balance reconciliation** and quantitative threshold checks against your configured parameters in `01_Rule_Parameter_Register`, flagging weight contradictions and threshold breaches immediately upon intake.

#### 2. The "PDF in the Shared Drive" Blind Spot
- **What happens in practice:** A team collects supplier lab reports in a shared folder and pastes filenames into a tracking sheet, assuming the component is now legally covered.
- **Why the common approach fails:** File presence does not verify validity. Suppliers routinely send expired **ISO/IEC 17025** reports, certificates covering a different polymer grade, or test results from an older packaging revision.
- **The consequence:** Market surveillance authorities or EU Authorized Representatives (EAR) reject the technical file during inspection because the evidence does not match the shipped packaging.
- **How this workbook addresses it:** `04_Data_Quality_Evidence_Check` enforces a **dual-state verification boundary**, keeping automated formula screening separate from manual **Expert Evidence Review** columns (`I:L`) so a record cannot be treated as verified until a human reviewer confirms the actual PDF scope and validity.

#### 3. The "Sent an Email to the Factory" Blind Spot
- **What happens in practice:** A missing PFAS declaration or expired PCR certificate is noticed during pre-production and followed up by email, then left outside the compliance tracker.
- **Why the common approach fails:** Email threads do not track SLA deadlines, remediation ownership, or the financial impact of emergency laboratory re-testing.
- **The consequence:** Open compliance gaps resurface right before port departure, causing shipment delays and unplanned emergency lab testing or box redesign costs.
- **How this workbook addresses it:** `05_Compliance_Gap_Action_Log` converts every non-conformity into a tracked **CAPA item** with an assigned owner, due date, remediation cost quote, and explicit **DoC-Blocker** indicator rolled up by SKU.

#### 4. The "95% Complete Means Ready to Ship" Blind Spot
- **What happens in practice:** Teams look at a high overall completion percentage across a product's packaging components and proceed to sign the **EU Declaration of Conformity**.
- **Why the common approach fails:** Progress bars average away critical legal blockers. Under **Regulation (EU) 2025/40**, a single missing certificate or failed heavy-metal test on a minor component (such as a 2-gram plastic cap) prevents the finished product from achieving compliance.
- **The consequence:** Signing an EU DoC while a blocking gap remains open creates direct regulatory exposure for the economic operator and signatory.
- **How this workbook addresses it:** `06_Compliance_Status_Doc_Index` applies a **three-gate readiness interlock**. A SKU only shows ready status when all three conditions pass simultaneously: **(1) 100% data completeness, (2) 100% approved human evidence review, and (3) zero open DoC-blocking CAPAs**.

---

### Why Understanding PPWR Rules Is Easy — But Applying Them Manually Breaks Down

Reading a single threshold—such as "heavy metals must not exceed 100 ppm" or "empty space must not exceed 50%"—is straightforward. Managing those rules across dozens of SKUs, multiple packaging tiers, and evolving supplier PDFs in an ad-hoc spreadsheet quickly breaks down because six operational variables must stay synchronized at once:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Multi-Tier Packaging Hierarchy** | Primary, secondary, and e-commerce transport parts get mixed into flat rows, making SKU-level weight sums and material roll-ups fragile. | `02_Product_Packaging_Register` enforces stable SKU-to-Component IDs categorized by packaging tier and material group. |
| **Changing Regulatory Parameters** | Thresholds (100 ppm metals, 50% void space, weight tolerances, currency rates) get hardcoded inside dozens of separate `IF` formulas that drift over time. | `01_Rule_Parameter_Register` centralizes all thresholds and tolerances so formulas pull parameters dynamically via lookup and `LET` logic. |
| **Mass-Balance & Void-Space Math** | Sub-component weights and box-to-product volume ratios require manual recalculation every time a factory revises a carton or resin weight. | Dynamic array formulas (`LET`, `XLOOKUP`, `SUMIFS`) automatically recompute weight variance and empty-space ratios as rows are appended. |
| **Evidence-to-Component Linkage** | A single lab test or **RecyClass / ISCC PLUS** certificate gets linked to the wrong SKU or remains marked "Pass" after a supplier changes materials. | Relational IDs tie every document reference in `03_Manufacturer_Data_Intake` to its exact component and separate formula checks from manual review in `04_Data_Quality_Evidence_Check`. |
| **CAPA Remediation & Cost Visibility** | Failed checks, follow-up dates, and lab testing quotes live in separate emails or project trackers disconnected from compliance status. | `05_Compliance_Gap_Action_Log` links gaps directly to SKUs and components, tracking owners, SLAs, DoC blockers, and total testing/remediation costs. |
| **Dynamic Summary Maintenance** | Adding new SKUs or supplier rows forces users to drag formulas down, repair broken ranges, and manually rebuild pivot tables before audits. | Modern Microsoft 365 dynamic arrays (`FILTER`, `UNIQUE`, `SORT`, `HSTACK`, `CHOOSECOLS`) spill updated diagnostics and SKU roll-ups automatically without formula dragging. |

---

### Everyday DIY Spreadsheets vs. This Workbook

Manual spreadsheets can work for a handful of static items, but they require substantial ongoing maintenance once supplier documents and multi-tier packaging rules interact. Here is how common manual workflows compare to the structured workflow inside this workbook:

| Real-World Challenge | Common DIY / Manual Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Collecting Supplier Packaging Specs** | Ad-hoc vendor sheets use inconsistent polymer names, mixed units, and unmapped SKU references that require manual cleanup before review. | Standardized intake tables (`02_Product_Packaging_Register` & `03_Manufacturer_Data_Intake`) enforce a repeatable, copy-paste-ready schema tied to unique Component IDs. |
| **Screening Quantitative Limits** | Users maintain custom `IF` / `VLOOKUP` chains that break when rows are added or thresholds change, leaving edge cases unscreened. | **23 pre-built PPWR audit rules** evaluate mandatory fields, relational IDs, mass-balance tolerances, 100 ppm heavy metals, PFAS declarations, PCR fields, and 50% void-space ratios automatically. |
| **Auditing Lab Reports & Certificates** | Typing a certificate number into a status column makes unverified documents appear "done," hiding expired or mismatched PDFs. | `04_Data_Quality_Evidence_Check` separates automated data screening from explicit manual reviewer sign-off columns (`I:L`), keeping human judgment visible and auditable. |
| **Tracking Remediation & Budgets** | Follow-ups for missing test reports stay in email threads, leaving leadership unsure which issues block launch or what re-testing will cost. | `05_Compliance_Gap_Action_Log` centralizes CAPA owners, SLA due dates, DoC-blocking flags, and laboratory/redesign cost roll-ups per SKU. |
| **Preparing Annex VII & EU DoC Sign-Off** | Teams manually assemble document lists right before shipment and risk signing the EU DoC based on incomplete progress percentages. | `06_Compliance_Status_Doc_Index` rolls up SKU readiness through a strict 3-gate interlock (Data Complete + Evidence Approved + Zero DoC Blockers) alongside an Annex VII document index. |

---

## Who This Is For & Supported Scenarios

### Target Users & Roles

This toolkit is built for teams seeking a practical **EU PPWR compliance checklist, Excel tracking workbook, and audit readiness system** without the cost and implementation overhead of enterprise PLM/ERP software:

- **Cross-Border E-Commerce Sellers (Amazon FBA Europe, Shopify DTC) & EU Importers:** Organize overseas factory packaging records, demonstrate due diligence to **EU Authorized Representatives (EAR)** and customs authorities, and reduce marketplace listing suspension risks under **Regulation (EU) 2025/40**.
- **Packaging Engineers & Packaging Technologists:** Manage primary, secondary, and e-commerce transport packaging BOMs, check **mass-balance weight tolerances**, verify **50% maximum void-space ratios**, and document **packaging minimisation** compliance.
- **Regulatory Affairs Managers & Product Compliance Officers:** Standardize **Annex VII technical file** indices, audit supplier declarations against **23 built-in PPWR rules**, maintain separation between automated screening and expert review, and enforce stage-gates prior to **EU Declaration of Conformity (EU DoC)** sign-off.
- **Supplier Quality Assurance (SQA) & Sourcing Managers:** Collect standardized vendor packaging declarations, track overdue **ISO/IEC 17025 lab reports** and **PCR chain-of-custody certificates**, manage CAPAs, and forecast testing budgets.
- **ESG, Sustainability & Packaging Compliance Consultants:** Use the **[Interactive Workflow Demo](https://hyvoid.github.io/eu-ppwr-compliance-tracker/)** to illustrate PPWR audit logic with clients, and deploy the **[Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker)** for repeatable portfolio gap analysis.

### Supported Industry Use Cases & Audit Scenarios

1. **Amazon FBA & EU Customs Pre-Shipment Annex VII Technical File Audits:** Convert scattered supplier PDFs and email attachments into a structured, SKU-level compliance index before inventory ships to EU fulfillment centers or undergoes inspection by market surveillance authorities or **EU Authorized Representatives (EAR)**.
2. **Post-Consumer Recycled (PCR) Plastic Content & EPR Eco-Modulation Verification:** Track component-level plastic weights and PCR declarations against **2030 and 2040 PCR targets**, flagging any PCR claim that lacks a linked chain-of-custody certificate (such as **RecyClass** or **ISCC PLUS**) or fails human review.
3. **E-Commerce Parcel & Transport Packaging 50% Empty-Space (Void-Space) Screening:** Evaluate grouped, transport, and e-commerce shipping packaging against **Regulation (EU) 2025/40** packaging minimisation limits—capping the **maximum empty space ratio at 50%** (including void fill such as bubble wrap, air pillows, and paper)—and log box-resizing CAPAs when thresholds are exceeded.
4. **PFAS Food-Contact Restrictions & 100 ppm Heavy Metal Lab Report Control:** Screen declared Lead, Cadmium, Mercury, and Hexavalent Chromium totals against the **100 ppm sum limit**, track food-contact PFAS declarations across paper, board, and plastic layers, and budget for re-testing when supplier lab reports expire.

### Scope & Legal Boundary

This tool is an operational data-validation, gap-tracking, and documentation-readiness system. It is **not** a substitute for formal legal counsel, accredited **ISO/IEC 17025 laboratory testing**, official regulatory rulings, or the statutory obligations of economic operators placing packaged goods on the EU market. Users remain responsible for verifying applicable legal exemptions, national EPR registrations, and the authenticity of underlying supplier certificates.

---

## Technical Details

The Excel workbook uses six interconnected worksheets powered by modern Microsoft 365 dynamic array functions (`LET`, `FILTER`, `XLOOKUP`, `UNIQUE`, `SORT`, `COUNTIFS`, `SUMIFS`, `HSTACK`, and `CHOOSECOLS`), with zero VBA macros.

| Worksheet Name | Primary Operational Function | Key Compliance Outputs |
| :--- | :--- | :--- |
| `01_Rule_Parameter_Register` | Maintain PPWR rule versions, regulatory thresholds, currency rates, and tolerances | Centralized regulatory baseline and assessment settings |
| `02_Product_Packaging_Register` | Register product SKUs, packaging tiers (primary/secondary/transport), component IDs, and suppliers | Structured Packaging Bill of Materials (BOM) master data |
| `03_Manufacturer_Data_Intake` | Capture supplier-submitted weights, dimensions, PCR recycled content, substance values, and doc IDs | Consolidated manufacturer technical declarations |
| `04_Data_Quality_Evidence_Check` | Execute automated formula diagnostics alongside dedicated manual expert review columns (`I:L`) | Automated data-quality flags + independent evidence review status |
| `05_Compliance_Gap_Action_Log` | Track non-conformities, CAPA remediation owners, SLA deadlines, testing costs, and DoC blockers | Actionable CAPA register with financial cost roll-ups |
| `06_Compliance_Status_Doc_Index` | Consolidate SKU-level readiness, Annex VII document references, EU DoC status, and open blockers | Executive compliance dashboard and prioritized gap queue |

<details>
<summary><strong>Click to expand: Data Flow, Capacity Specs, Browser Trial Boundary, Formula Patterns (<code>LET</code>) & Validation Rules</strong></summary>

### Controlled 7-Stage Data Flow (Excel Workbook)

1. **Configure Rules & Parameters (`01_Rule_Parameter_Register`):** Establish assessment date, rule-library version, heavy-metal/PFAS thresholds, void-space limits, and weight tolerances.
2. **Register Products & Packaging BOM (`02_Product_Packaging_Register`):** Create stable component IDs linking products, packaging levels, materials, and responsible manufacturers.
3. **Collect Manufacturer Submissions (`03_Manufacturer_Data_Intake`):** Record supplier technical measurements, recycled-content declarations, and external document repository IDs.
4. **Run Automated Data-Quality Checks (`04_Data_Quality_Evidence_Check`):** Trigger formula-based screening for missing fields, mass-balance mismatches, and threshold breaches.
5. **Conduct Expert Evidence Review (`04_Data_Quality_Evidence_Check`):** Record qualified human reviewer decisions verifying whether external test reports and certificates support the regulatory claim.
6. **Log & Resolve CAPA Gaps (`05_Compliance_Gap_Action_Log`):** Assign remediation owners, deadlines, laboratory testing quotes, and EU DoC-blocking indicators.
7. **Evaluate Product-Level Readiness (`06_Compliance_Status_Doc_Index`):** Consolidate data completeness, evidence approval, and open blockers before Annex VII technical file sign-off.

### Browser Demo Technical Boundary

The GitHub Pages site (`https://hyvoid.github.io/eu-ppwr-compliance-tracker/`) is a standalone client-side HTML trial experience intended solely to illustrate core PPWR logic (such as weight tolerance checks, empty-space ratio calculation, and an illustrative readiness view). It does not replicate the 6-sheet relational schema, the full 23-rule dynamic array engine, multi-SKU portfolio storage, or the CAPA financial roll-up implemented in the `.xlsx` workbook.

### Workbook Capacity & Excel Version Compatibility

| Data Domain | Planned Design Capacity |
| :--- | ---: |
| Regulatory rule records | 200 |
| Packaging BOM components | 500 |
| Manufacturer data intake records | 1,000 |
| Compliance gap & CAPA records | 1,000 |
| Product SKUs | 50 |

**System Requirements:** Microsoft 365 (Desktop or Web) or Excel 2021/2024 environments supporting dynamic array functions (`LET`, `FILTER`, `XLOOKUP`, `HSTACK`, `CHOOSECOLS`). Legacy Excel 2016 and Excel 2019 do not support the required dynamic array formula engine.

### Critical Implementation & Operational Safeguards

1. **Keep Automated Checks Separate from Expert Review:** In `04_Data_Quality_Evidence_Check`, columns `I:L` are reserved exclusively for manual expert review inputs, while adjacent columns compute automated formula diagnostics. Do not overwrite formula columns or treat automated "Pass" flags as a substitute for manual document inspection.
2. **Preserve Row Alignment Across Source and Review Tables:** Position-dependent formulas rely on stable row alignment between `02_Product_Packaging_Register`, `03_Manufacturer_Data_Intake`, and `04_Data_Quality_Evidence_Check`. Do not insert, delete, or sort rows mid-table without re-aligning dependent review records; always append new records at the bottom of the designated tables.
3. **Protect Dynamic Array Spill Ranges:** Summary views use `FILTER`, `UNIQUE`, and `SORT` to spill multi-row outputs dynamically. Keep spill zones clear of manual text entry to avoid `#SPILL!` errors.

### Formula Reference: Parameterized Threshold Checks with `LET`

The workbook uses `LET` to bind intermediate variables inside validation formulas, improving auditability and calculation performance:

```excel
=LET(
    actual_value, B2,
    threshold, C2,
    IF(actual_value<=threshold, "Within Threshold", "Review Required")
)
```

### Summary of Automated Validation Rules

| Validation Area | Automated Formula Check | Operational Action Required |
| :--- | :--- | :--- |
| **Mandatory Fields** | Detect blank required attributes across BOM and supplier intake sheets | Request missing technical specifications from manufacturer |
| **Relational ID Matching** | Verify product IDs, component IDs, and supplier IDs match across sheets via `XLOOKUP` | Resolve orphaned records or mismatched component codes |
| **Numeric Weight Tolerances** | Compare sum of sub-component weights against declared total weight within configured % tolerance | Investigate mass-balance discrepancies with supplier |
| **Heavy-Metal Limits (100 ppm)** | Compare reported Pb, Cd, Hg, and Cr(VI) sum against configured threshold | Flag exceedances for ISO/IEC 17025 lab verification or material substitution |
| **Recycled Content (PCR)** | Check presence and numerical validity of Post-Consumer Recycled content fields | Verify chain-of-custody certificates and mass-balance documentation |
| **Packaging Void-Space Ratio** | Calculate `(Outer Volume - Product Volume) / Outer Volume` against max 50% empty-space threshold | Trigger packaging minimisation redesign or document technical exemption |
| **Evidence Reference Linkage** | Verify every compliance claim references a document ID in the external repository | Audit the actual PDF report for scope, validity date, and test standard |
| **Review State Separation** | Distinguish automated screening flags from manual reviewer sign-off columns | Obtain formal regulatory reviewer decision before closing record |
| **CAPA & Blocker Tracking** | Roll up open gaps, overdue dates, testing costs, and DoC-blocking flags per SKU | Hold EU Declaration of Conformity sign-off until all blockers close |

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below.

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the product issue form](https://github.com/HyVoid/eu-ppwr-compliance-tracker/issues/new?template=bug-report.yml) *(use the **Report a bug** issue form and include the workbook/tool version, workflow area, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy reminder: Share anonymized or synthetic data only. Do not upload confidential supplier declarations, ISO/IEC 17025 laboratory reports, unreleased packaging specifications, customer SKU lists, proprietary material formulations, credentials, or screenshots containing sensitive business records._

---

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook:** [View EU PPWR & Packaging EPR Compliance Tracker in the Workshop](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

- **[shopify-etsy-vat-calculator](https://github.com/HyVoid/shopify-etsy-vat-calculator)** — Calculate and validate monthly multi-country VAT liabilities across Shopify and Etsy transaction data for European e-commerce compliance.
- **[flight-duty-tracker](https://github.com/HyVoid/flight-duty-tracker)** — Interpret regulatory aviation compliance rules into auditable operational flight duty time constraints.
- **[Reckon-IIF-Converter](https://github.com/HyVoid/Reckon-IIF-Converter)** — Convert CRM invoice exports into validated, import-ready accounting file formats to reduce financial migration and reconciliation risk.

---

## Privacy & Data Handling Notice

Please use synthetic or adequately de-identified examples when reporting an issue or participating in public discussions. Do not publish raw workbooks, supplier or customer records, laboratory test reports, unreleased packaging specs, confidential commercial data, credentials, or screenshots containing sensitive information in public GitHub issues or discussions.

For browser-based tools (including the GitHub Pages workflow demo), do not infer data storage, transmission, or retention behavior from the user interface alone. Review the current implementation and applicable data-handling notes before testing with real business data. When uncertain, use synthetic data only.

## License

The source files, documentation, and browser workflow demo in this repository are distributed under the **Apache License 2.0**. See [`LICENSE`](./LICENSE) for the full license text. The downloadable Excel workbook obtained through Theseus Workshop is governed by the access and license terms stated on its product page.

---

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View EU PPWR & Packaging EPR Compliance Tracker in the Workshop](https://theseusworkshop.com/l/kbsrhr?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=eu-ppwr-compliance-tracker) to inspect workbook previews and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
