# Master Box program

![Status](https://img.shields.io/badge/Status-Ongoing-yellow)
![Platform](https://img.shields.io/badge/Platform-Windows%20Forms-blue)
![Tech](https://img.shields.io/badge/Tech-C%23%20%7C%20MSSQL-informational)

## 📌 Project Overview
&emsp; This project is built to help with Quality Control (QC) in the production line. It manages data for the 'Master Box' which is an important tool used to check if machines are working correctly. The system changes the process from recording data in Excel to a database that connects directly to the machine's program. This ensures that every Master Box is in good condition and has not expired. It helps to reduce defective products and makes the checking process more reliable.

### 🔒 Note on Source Code
> **Disclaimer:**
> This project was developed professionally for a private client / company.
> Due to Non-Disclosure Agreements (NDA) and proprietary rights, the **source code cannot be made public**.
> This repository serves as a **showcase** of the application's functionality, UI design, and my technical contributions.

---

## 📸 Screenshots & Demo

### 1. Login page
![Dashboard Screenshot](images/LoginPage.png)

*Login Page: Checks if the user has permission to access the program*

### 2. Main menu page
![Data Grid Screenshot](images/MenuPage.png)

*Main Menu: The user can choose from 4 main options.*

* *1. Input master*
* *2. Master lists*
* *3. Dashboard*
* *4. Generate tag (Future plan)*


### 3. Input master data page
![Input master data Screenshot](images/InputMasterPage.png)

*Input Page: Used to enter Master data. The user can add up to 10 items per box. After clicking 'Save data' the system shows a summary input to confirm before saving data.*

### 4. Master lists page
![Master lists Screenshot](images/MasterlistsPage.png)

*Master lists page: Shows the details of items inside each Master Box. the user can also use this page to select and edit specific items if there is a problem or if the spec changes.*

### 5. Update master data
![Update master data Screenshot](images//UpdateMasterPage.png)

*Update master data: When the user choose an item, this screen appears to let the user update the spec and add the reason why they changes the item.*

### 6. Dashboard page
![Dashboard Screenshot](images/Dashboard.png)

*Dashboard: Shows the lifetime status of Master Boxes. It tells the user if they are in good condition, near expiration, or already expired.*

### 7. Generate tag page (Future plan)
*Generate tag page: Creates tags with barcodes to stick on the boxes. The barcode links the box data to the machine program to prevent using the wrong or expired boxes.*

### 8. Email Notification
![Email Screenshot](images/EmailAlert.png)

*Email Notification: Sends an email alert when a Master Box is near expiration or has already expired.*

---

## 🎯 Objectives
* **Data Integrity:** To store all Master Box data in a Centralized Database. This prevents lost data and duplicate information.

* **Validation information:** To build an automatic checking system that sends data directly to the machine. This reduces mistakes caused by human error.

* **Preventive Maintenance:** To track and alert the Lifetime status of master box. This helps plan for replacements on time before it affects the production line.

---

## 🏆 Benefits & Business Impact

### 1. Quality Assurance & Risk Management
* **100% Machine Verification Compliance:** Guarantees that every machine is checked with the correct and valid Master Box before starting. If the check fails, the system stops the machine immediately (Interlock).

* **Zero Defect Outflow:** Prevents defect products reaching the customer because the machine is forced to work only after passing the check.

* **Preventive Alert System:** Sends a warning before a Master Box expires. This avoids the risk of having no tools to use or using old/damaged ones.

### 2. Operational Efficiency
* **Reduce Setup Time:** Saves time spent searching for documents or checking history by hand. 

* **Automated Workflow:** Changes repetitive manual tasks into system tasks. This reduces the workload.

### 3. Data Integrity & Traceability
* **Paperless Transformation:** Stops using paper logs and saves data automatic to prevents lost data.

* **Full Traceability:** Can trace back to see "Which machine made this lot?" and "Which master Box was used?". To solving quality issues or customer audits.

### 4. Cost Reduction
* **Minimize Scrap Cost:** Reduces the cost of scrap caused by machine errors when they are not tested properly.

* **Asset Optimization:** Helps to use the master box until its full lifetime and helps user to prepare new box only when necessary, so the user don't need to make a stock too much.

---

## 🖧 Process diagram
![Process Diagram](images/Flowdiagram.png)

---

## ⚙️ Features
* **Master Data Registration:** A system to register new master boxes, It allows saving specific parameters and the exact start date.

* **Data Management System:** A screen to search, check, edit data. It shows information in a datatable helping users check easily.

* **Lifetime Monitoring Dashboard:** A dashboard that shows the lifetime of all master boxes in real-time. Users can see which boxes are near expiration or already expired.

* **Email Notification:** Automatically checks expiration dates and sends email alerts so users can prepare a new master box in time.

#### Note: Next Step - Create Tag & Barcode Generation to help identify boxes faster.

---

## 🗄️ Database Architecture

### 📊 Schema Design Concept
* **Centralized Data:** Combine data into one places, All user can see and use the same data.
* **Normalization:** Design tables using 3NF principles to reduce data redundancy.
* **Denormalized:** Store some duplicate data to make data retrieval faster and easier.

### 🧩 Diagram

![ER Diagram](images/ERDiagramInputmaster.png)

*Description: ER Diagram for the Input master boxes.*



### 🚀 Performance & Scalability features
* **High Frequency Logging:** Designed to handle high-volume, concurrent data insertion from multiple machines simultaneously.
* **Smart Indexing:** Implemented `index` on frequently queried columns to optimize historical data retrieval speed.

### 🔒 Security Implementation
* **Dedicated Database User:** Avoided using the `sa` (System Admin) account by creating a dedicated user account specifically for the application's connection.
* **Least Privilege Principle:** Restricted database permissions to essential CRUD Operations (Create, Read, Update, Delete) only, preventing unauthorized changes to the table structures or schema.

---

## 🛠 Tech Stack
* **Language:** C#
* **Framework:** .NET Framework / Windows Forms
* **Database:** Microsoft SQL Server (MSSQL)
* **Tools:** Visual Studio, Git

---

## 💡 Technical Challenges & Solutions
* **Challenge:**
    * **Dashboard Display:** Showing data on the dashboard for all models. When a new model is added to the database, the system must detect and check it automatically without manual updates.
    * **Tag generation:** Generating Master Box tags that must follow a specific format and calculation rules. The system must also export this data as an Excel file.
* **Solution:** 
    * **Data Filtering**: The system filters data by "Model" first, and then checks the "Lifetime" status to display the correct information on the screen.

---

## 🚧 In Development & Roadmap
* [ ] **Phase 2:** Generate master box tag and barcode for the Check Master program. This ensures the correct box is used and has not expired. 
* [ ] **Phase 3:** Develop a system to collect data directly from the machine, This prevents human error during data entry.

---

## 📬 Contact Me
* **Name:** Pawarade Liangkobkij
* **Email:** l.pawarade@gmail.com




