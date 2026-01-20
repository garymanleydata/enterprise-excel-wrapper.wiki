# **Data Governance & Strategy Framework**

This document outlines the strategic mandate, operational goals, and governance protocols for the **Enterprise Excel Writer** project. It adopts a strategic lens consistent with best practice, focusing on data as a strategic asset, operational efficiency, and robust governance.

## **1\. Strategic Mandate & Purpose**

In alignment with modern data strategy, this project moves beyond viewing reporting as a mere "output" and treats the *process* of reporting as an area ripe for optimisation.

### **The Problem statement**

Legacy reporting often relies on high-friction manual processes—analysts copying and pasting data into Excel, formatting cells by hand, and manually distributing files. This "Generation 1" approach (manual, reactive) traps high-value data talent in low-value repetitive tasks.

### **The Project Purpose**

The primary purpose of the **Enterprise Excel Writer** is to streamline and automate the production of pixel-perfect Excel reports within the Microsoft Fabric ecosystem.

By abstracting complex Python logic into a simple, configuration-driven library, we aim to:

1. **Automate Manual Tasks:** Remove the need for manual formatting, copy-pasting, and cosmetic adjustments.  
2. **Liberate Analyst Capacity:** Free up analysts to focus on insight generation, strategy, and "Generation 2/3" data activities rather than data mechanics.  
3. **Ensure Consistency:** Guarantee that every report leaving the organisation aligns with corporate branding and formatting standards automatically.

## **2\. Developer Experience & Democratisation**

A key pillar of a successful data strategy is **Data Literacy** and accessibility. Complex tools that only "Data Scientists" can use create bottlenecks.

### **The Aim**

Our aim is to make the experience of generating enterprise-grade reports as easy as possible for other developers and analysts, regardless of their Python proficiency.

### **The Approach**

* **Abstraction:** We hide the complexity of the xlsxwriter library behind intuitive functions like fAddTitle and fWriteDataframe.  
* **Configuration over Coding:** By using a SQL-based report\_config table, we allow style changes (e.g., rebranding from Blue to Red) to happen without touching a single line of code.  
* **Reverse Engineering:** The inclusion of the Decompiler tool allows analysts to "bring their own code" by converting legacy spreadsheets into Python scripts automatically, lowering the barrier to entry for migration.

## **3\. Data Governance & Security**

While automation drives value, it introduces governance challenges. The Carruthers & Jackson framework emphasizes that **Data Governance is not a blocker, but a safety rail for innovation**.

When data is exported from a governed environment (Microsoft Fabric / Power BI) into a static artifact (Excel), it crosses a "Governance Boundary".

### **The "Export Paradox"**

In Fabric, data is governed by Row-Level Security (RLS), workspace permissions, and audit logs. Once that data is written to an Excel file and emailed, **those protections vanish**. The security model shifts from "System-managed" to "File-managed".

### **Key Governance Risks**

1. **Permission Bypass:** A user with access to the Fabric notebook can generate a report containing data they are allowed to see, but then email that file to someone who *should not* see it.  
2. **PID/PII Exposure:** If Personal Identifiable Data (PID) is included in the dataframe dfInput, it will be written to the Excel file. There is no automatic masking in the Excel writer unless explicitly coded.  
3. **Stale Data:** Unlike a Power BI report, an Excel file is a snapshot in time. It immediately becomes "out of date" the moment it is generated.

### **Security Protocols for Analysts**

To mitigate these risks, all developers utilising this library must adhere to the following principles:

#### **1\. Data Minimisation**

* **Principle:** Only export exactly what is needed for the specific business question.  
* **Action:** Explicitly drop PID columns (Names, NHS Numbers, Addresses) from the dataframe *before* passing it to fWriteDataframe, unless there is a documented legal basis for sharing that data in a static format.

#### **2\. Access Control Awareness**

* **Principle:** The creator of the file is responsible for its lifecycle.  
* **Action:** Files generated in the Lakehouse (/Files/) inherit the permissions of the Lakehouse. Ensure that the destination folder has appropriate Access Control Lists (ACLs) applied so that unauthorised users cannot download the generated reports.

#### **3\. Classification Banners**

* **Principle:** Data must be labelled according to its sensitivity.  
* **Action:** Use the fAddBanner function to explicitly stamp every report with its classification (e.g., OFFICIAL SENSITIVE).  
  vReport.fAddBanner("OFFICIAL SENSITIVE \- CONTAINS PERSONAL DATA", "Warning")

## **4\. Conclusion**

This project represents a strategic shift towards **Automated Governance**. By baking our standards (formatting, banners, disclaimers) into the code itself, we ensure that doing the "right thing" is also the "easiest thing" for our analysts.