# Rideau Canal Real-time Monitoring System  
### CST8916 – Remote Data and Real-time Applications  
### Final Project – 30%  

## Student Information
- **Name:** Abijith Anil  
- **Student ID:** 041194855  
- **Course:** CST8916 – Fall 2025  

---

#  Project Overview

The Rideau Canal Skateway is one of Ottawa’s most iconic winter attractions.  
To ensure public safety, the National Capital Commission (NCC) requires real-time monitoring of ice conditions across three locations:

- **Dow's Lake**
- **Fifth Avenue**
- **NAC (National Arts Centre)**

This project implements a **full end-to-end real-time monitoring system** using:

- **Simulated IoT sensors**
- **Azure IoT Hub**
- **Azure Stream Analytics**
- **Azure Cosmos DB**
- **Azure Blob Storage**
- **A Web Dashboard hosted on Azure App Service**

The system collects data, processes it every 5 minutes, stores it, and displays it live on a responsive dashboard.

---

#  System Architecture

## Architecture Diagram  
(`/architecture/architecture-diagram.png`)


---

#  System Objectives

 Simulate real sensor readings every 10 seconds  
 Process data in real time using 5-minute tumbling windows  
 Compute safety status based on ice thickness and temperature  
 Store results in Cosmos DB for fast dashboard queries  
 Archive all windows to Blob Storage  
 Visualize live canal conditions on a web dashboard  
Deploy the dashboard to Azure App Service  

---

#  Implementation Summary

## 1. IoT Sensor Simulation  
**Repository:**  
👉 https://github.com/anil0015/rideau-canal-sensor-simulation  

**Key Features:**
- Sends data every 10 seconds
- Three independent sensors (NAC, Dow’s Lake, Fifth Avenue)
- JSON payload format:
```json
{
  "location": "nac",
  "ice_thickness": 32.5,
  "surface_temp": -5.1,
  "snow_accumulation": 4.2,
  "external_temp": -6.8,
  "timestamp": "2025-12-10T03:22:10Z"
}

## 2. Azure IoT Hub

**Technologies:** Python, Azure IoT SDK

- Created **3 IoT devices** (one per location)
- Sensor simulator sends **MQTT messages** to IoT Hub
- Verified ingestion through **IoT Hub Metrics (Messages Received)**

---

## 3. Azure Stream Analytics Job

**Query file:**  
`/stream-analytics/query.sql`

### **Functionality**
- Reads streaming data from **Azure IoT Hub**
- Aggregates data using **5-minute tumbling windows**
- Outputs:
  - **Cosmos DB** (processed real-time data)
  - **Blob Storage** (archived data)

### **Safety Logic Implemented**
- **Safe** → Ice ≥ **30 cm** AND Surface Temp ≤ **-2°C**
- **Caution** → Ice ≥ **25 cm** AND Surface Temp ≤ **0°C**
- **Unsafe** → All other conditions

---

## 4. Azure Cosmos DB

- **Database:** `RideauCanalDB`  
- **Container:** `SensorAggregations`  
- **Partition Key:** `/location`  
- **Document ID Format:**  
(location)-(window end)

---

### **Example Cosmos DB Document**
```json
{
  "id": "nac-2025-12-11T03:05:00Z",
  "location": "nac",
  "window_end": "2025-12-11T03:05:00Z",
  "avg_ice_thickness": 32.7,
  "min_ice_thickness": 29.7,
  "max_ice_thickness": 35.6,
  "avg_surface_temp": -9.1,
  "reading_count": 2,
  "safety_status": "Safe"
}

```

### **5. Azure Blob Storage**

**Container:** `historical-data`

---

### **File Structure**

aggregations/YYYY-MM-DD/HH-mm.json


---

### **Purpose**
- Used for long-term archival of aggregated Stream Analytics output  
- Stores every **5-minute tumbling window summary** as JSON

## **6. Web Dashboard (Node.js)**

**Repository:**  
 https://github.com/anil0015/rideau-canal-dashboard

### **Features**
- Auto-refresh every 30 seconds  
- Live data cards for Dow's Lake, Fifth Ave, and NAC  
- Real-time safety status indicators  
- Historical trend charts (last 1 hour)  
- Backend built using **@azure/cosmos** SDK  
- Deployed using **Azure App Service (Node.js)**  

### **Dashboard Files**
- `server.js`
- `/public/index.html`
- `/public/app.js`
- `/public/styles.css`

---

##  **Repository Links**

### **1. Main Documentation Repository**
📘 https://github.com/anil0015/rideau-canal-monitoring

### **2. Sensor Simulation Repository**
📡 https://github.com/anil0015/rideau-canal-sensor-simulation

### **3. Web Dashboard Repository**
 https://github.com/anil0015/rideau-canal-dashboard

---

##  **Video Demonstration**
 **

---

##  **Setup Instructions**

### **Prerequisites**
- Azure Subscription (Azure for Students)
- Node.js 18+
- Python 3.10+
- Azure CLI

---

### 🔹 **1. Setup Sensor Simulation**
Clone and run:

```bash
pip install -r requirements.txt
python sensor_simulator.py

## **2. Configure IoT Hub**

- Create **3 IoT devices**:
  - `dows-lake`
  - `fifth-ave`
  - `nac`
- Copy each device's **connection string** into the sensor simulator.

---

## **3. Configure Stream Analytics**

- **Input:** IoT Hub  
- **Output 1:** Cosmos DB  
- **Output 2:** Blob Storage  
- Use the query located at:

/stream-analytics/query.sql


---

## **4. Configure Cosmos DB**

- **Database:** RideauCanalDB  
- **Container:** SensorAggregations  
- **Partition Key:** `/location`  
- **Document ID Format:**
{location}-{timestamp}

---

## **5. Deploy Dashboard**

### **Run Locally**
```bash
npm install
npm start

## 🚀 Deploy to Azure

### Azure App Service
- **Environment:** Node.js 18 LTS  
- Deploy the dashboard using GitHub Actions or Zip Deploy.

---

## 📸 Screenshots (Required)

Store these inside:  
`/screenshots/`
│
├── 01-iot-hub-devices.png
├── 02-iot-hub-metrics.png
├── 03-stream-analytics-query.png
├── 04-stream-analytics-running.png
├── 05-cosmos-db-data.png
├── 06-blob-storage-files.png
├── 07-dashboard-local.png
└── 08-dashboard-azure.png

---

## 📊 Results & Analysis

- Successfully simulates **3 IoT sensors**
- IoT Hub receives messages **every 10 seconds**
- Stream Analytics produces **5-minute tumbling window aggregations**
- Cosmos DB stores **real-time** aggregated documents
- Blob Storage archives **historical JSON snapshots**
- Dashboard displays:
  - Live real-time values  
  - Historical charts  
  - Safety status indicators  

**End-to-end real-time data pipeline verified.**

---

## 🧩 Challenges and Solutions

### 1. Cosmos DB not writing data
**Fix:** Added an `id` field  
Format:
{location}-{window_end}

### 2. Stream Analytics error: “Selected output not referenced”
**Fix:** Used **two separate SELECT queries**, one for Cosmos DB, one for Blob Storage.

### 3. Dashboard CORS issues
**Fixes:**
- Enabled **CORS** in Azure App Service  
- Updated frontend `fetch()` logic

### 4. Unrealistic sensor values breaking safety logic
**Fix:** Added realistic ranges and clamping in simulator code.

---

##  AI Tools Disclosure

Gemini was used for:
- Formatting and structuring documentation   
- Assistance with Stream Analytics query debugging  
- Frontend JavaScript improvements  

---

##  References



