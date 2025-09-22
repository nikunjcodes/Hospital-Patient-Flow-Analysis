# ⏱️ Real-Time Patient Flow Analytics on Azure

## 📌 Project Overview

This project demonstrates a **real-time healthcare data engineering pipeline** on **Azure Cloud** to analyze **patient flow across hospital departments**.  
The pipeline ingests streaming data, processes it in **Azure Databricks (PySpark)**, stores curated data in **Azure Synapse SQL Pool**, and visualizes hospital KPIs in **Power BI**.

- **Part 1 – Data Engineering**: Build the real-time ingestion + transformation pipeline.
- **Part 2 – Analytics**: Connect Synapse to Power BI and design an interactive dashboard for hospital KPIs.

---

## 🎯 Objectives

- Collect **real-time patient data** via **Azure Event Hub**
- Process and cleanse data using **Databricks** (Bronze → Silver → Gold layers)
- Implement a **star schema** in Synapse SQL Pool for efficient querying
- Enable **version control** with Git for reproducibility
- Build a **Power BI dashboard** to track hospital operations and KPIs

---

## 🛠️ Tools & Technologies

- **Azure Event Hub** – Real-time data ingestion
- **Azure Databricks (PySpark)** – ETL processing
- **Azure Data Lake Storage (ADLS Gen2)** – Raw & curated data storage
- **Azure Synapse SQL Pool** – Data warehouse for analytics
- **Power BI** – Dashboarding & visualization
- **Python 3.9+** – Data simulation & processing
- **Git** – Version control

---

## 📐 Data Architecture

The pipeline follows a **multi-layered data lakehouse architecture**:

- **Bronze Layer** → Raw JSON data from Event Hub stored in ADLS
- **Silver Layer** → Cleaned & structured data (schema validation, null handling)
- **Gold Layer** → Aggregated & transformed data (ready for BI consumption)

---

## ⭐ Star Schema Design

The **Gold Layer** data is modeled in **Synapse SQL Pool** using a **Star Schema** for optimized analytics:

- **Fact Table**

  - `FactPatientFlow` → patient visits, timestamps, wait times, discharge

- **Dimension Tables**
  - `DimDepartment` → department details
  - `DimPatient` → patient demographics
  - `DimTime` → date & time dimension

---

## ⚙️ Step-by-Step Implementation

### 1️⃣ Event Hub Setup

- Created **Event Hub namespace** and **patient-flow hub**
- Configured **consumer groups** for Databricks streaming

### 2️⃣ Data Simulation

- Built `patient_flow_generator.py` → streams **fake patient data** (departments, wait time, discharge status) into Event Hub

### 3️⃣ Storage Setup

- Configured **Azure Data Lake Storage (ADLS Gen2)**
- Created containers for **bronze, silver, and gold** layers

### 4️⃣ Databricks Processing

- **Notebook 1** → Reads Event Hub stream into Bronze
- **Notebook 2** → Cleans & validates schema into Silver
- **Notebook 3** → Aggregates & transforms into Gold (Star Schema tables)

### 5️⃣ Synapse SQL Pool

- Created **dedicated SQL Pool**
- Executed schema creation & **fact/dimension table queries**

### 6️⃣ Version Control

- Implemented **Git-based version control**
- Stored SQL scripts, notebooks, and simulation code

---

## 📊 Data Analytics

After implementing the pipeline, data was **visualized in Power BI** by connecting directly to **Azure Synapse SQL Pool**.

### 🔗 Synapse → Power BI

- Direct SQL connection to Synapse
- Imported **FactPatientFlow** & **Dimension tables**
- Established relationships for Star Schema

### 📈 Dashboard Features

- **Bed Occupancy Rate** by department & gender
- **Patient Flow Trends** (admissions, wait times)
- **Department-Level KPIs** (length of stay, total patients)
- **Interactive Filters & Slicers** (e.g., gender, department)

---

## ✅ Key Outcomes

- **End-to-End Pipeline**: From **real-time ingestion → transformation → warehouse → analytics**
- **Scalable Architecture**: Can adapt to other hospital datasets easily
- **Business Insights**: Hospital admins can monitor **bed usage, patient flow, & department efficiency** in real time
- **Portfolio Value**: Showcases both **Data Engineering & Analytics skills** in one project
