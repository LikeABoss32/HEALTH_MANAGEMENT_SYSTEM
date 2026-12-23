# 🏥 MedixFlow

### Hospital Management System with Trend Analysis & ML Forecasting

**A centralized, role-based Hospital Management System (HMS) built with PHP & MySQL, integrated with a Python Streamlit Analytics Dashboard for disease trend visualization, geographical mapping, and machine learning-based appointment forecasting.**

---

## 📖 Overview

Modern hospitals often struggle with fragmented departmental workflows, manual record-keeping, and a lack of data-driven insights—leaving them "data-rich but insight-poor." **MedixFlow** solves this by unifying patient registration, conflict-free appointment scheduling, digital treatment records, automated billing, and predictive healthcare analytics into a single ecosystem.

---

## 📸 Screenshots

> **Note:** Create a `screenshots/` folder in your repository and upload your project images using the filenames below (or update the paths to match your image files).

### Landing & Authentication

| Home Page | Registration Screen | Sign In |
| :---: | :---: | :---: |
| ![Home Page](screenshots/home.png) | ![Registration](screenshots/register.png) | ![Sign In](screenshots/login.png) |

### Role-Based Dashboards

| Patient Dashboard | Doctor Dashboard | Admin Dashboard |
| :---: | :---: | :---: |
| ![Patient Dashboard](screenshots/patient_dashboard.png) | ![Doctor Dashboard](screenshots/doctor_dashboard.png) | ![Admin Dashboard](screenshots/admin_dashboard.png) |

### Core Hospital Workflows

| Book Appointment | Approved Appointments | Treatment & Prescription Records |
| :---: | :---: | :---: |
| ![Book Appointment](screenshots/book_appointment.png) | ![Approved Appointments](screenshots/approved_appointments.png) | ![Prescription Records](screenshots/prescription_records.png) |

### Hospital Analytics Dashboard (Streamlit)

| Overview & Filters | Busiest Hours & Heatmap | Seasonal Analysis |
| :---: | :---: | :---: |
| ![Analytics Overview](screenshots/analytics_overview.png) | ![Heatmap](screenshots/analytics_heatmap.png) | ![Seasonal Analysis](screenshots/analytics_seasonal.png) |

| Geographical Analysis (India) | Department & Doctor Performance | ML Prediction & Forecast |
| :---: | :---: | :---: |
| ![Geo Analysis](screenshots/analytics_geo.png) | ![Dept Performance](screenshots/analytics_dept.png) | ![ML Prediction](screenshots/analytics_ml.png) |

---

## ✨ Key Features

### 1. Role-Based Access Control (RBAC)
* **Patients:** Register securely (with a live password strength meter), book appointments by department/doctor/slot, view medical & treatment history, print prescriptions, and download bills.
* **Doctors:** View daily/pending/approved appointments, access complete patient histories, record diagnoses, and issue digital prescriptions.
* **Administrators:** Approve/reject/delete pending appointments, add/manage doctors and departments, manage treatment types & medicines, and monitor hospital-wide KPIs and earnings.

### 2. Core Hospital Operations
* **Conflict-Free Appointment Scheduling:** Real-time validation prevents double-booking and ensures doctor availability.
* **Digital Treatment Records:** Doctors log diagnoses, descriptions, and prescriptions linked directly to appointments.
* **Automated Billing Generation:** Automatically calculates bills (including tax) directly from recorded treatments.

### 3. Streamlit Analytics & ML Forecasting Dashboard
* **Interactive Filters:** Filter data by *Date Range, Year, City, Department, Gender,* and *Season*.
* **Overview & KPIs:** Track total patients, filtered appointments, cities covered, busiest department, and bed capacity/occupancy.
* **Time & Seasonal Analysis:** Visualize appointment volume trends (Line/Bar/Area charts), busiest hours of the day, Day vs. Hour heatmaps, and seasonal shares (*Summer/Pre-Monsoon, Monsoon, Post-Monsoon, Winter*).
* **Geographical Mapping:** City-level scatter map of India showing patient/appointment hotspots.
* **Department & Doctor Performance:** Compare department loads and doctor ratings vs. appointments.
* **ML Prediction Module:** Forecast future appointment volumes (7–365 days) using *Linear, Quadratic,* or *Exponential* trend models.

---

## 🛠️ Tech Stack

### Web Application (HMS)
* **Frontend:** HTML5, CSS3, JavaScript (ES6+), Font Awesome
* **Backend:** PHP 8.0+ (Apache Server via XAMPP/WAMP/LAMP)
* **Database:** MySQL 8.0+ (Relational Database)
* **Security:** Bcrypt password hashing (`password_hash` / `password_verify`), PHP Sessions, RBAC

### Analytics & ML Module
* **Framework:** Python 3.9–3.11, Streamlit
* **Data Processing & ML:** Pandas, NumPy (`np.polyfit`)
* **Visualization:** Plotly, Matplotlib

---

## ⚙️ System Architecture & Workflow

```text
┌───────────────────┐       ┌────────────────────────┐       ┌────────────────────┐
│  Presentation     │       │   Application Tier     │       │     Data Tier      │
│  HTML / CSS / JS  │ ◄───► │   PHP 8 + Apache       │ ◄───► │   MySQL 8.0        │
│  (Role Dashboards)│       │   (Auth, CRUD, Billing)│       │   (ACID Relational)│
└───────────────────┘       └────────────────────────┘       └─────────┬──────────┘
                                                                       │ (Exported CSV/XLSX)
                                                                       ▼
                                                             ┌────────────────────┐
                                                             │  Analytics Layer   │
                                                             │  Python Streamlit  │
                                                             │  + Plotly + ML     │
                                                             └────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites
* [XAMPP](https://www.apachefriends.org/) / WAMP / LAMP (with PHP 8.0+ and MySQL 8.0+)
* [Python 3.9+](https://www.python.org/) and `pip`

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/MedixFlow.git
cd MedixFlow
```

### 2. Setup the PHP-MySQL Hospital Management System
1. Move or copy the web app folder into your server's root directory (e.g., `C:\xampp\htdocs\MedixFlow`).
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Open `http://localhost/phpmyadmin` and create a new database (e.g., `medixflow` or `hms`).
4. Import the provided `.sql` file from the project repository into your newly created database.
5. Update your database connection settings in `connect1.php` (host, username, password, database name).
6. Open your browser and navigate to:
   ```text
   http://localhost/MedixFlow
   ```

### 3. Setup the Streamlit Analytics Dashboard
1. Navigate to the analytics directory (if in a separate folder):
   ```bash
   cd analytics
   ```
2. Install the required Python packages:
   ```bash
   pip install streamlit pandas numpy plotly matplotlib openpyxl
   ```
3. Ensure your exported dataset (`Clinic_db_with_metadata.xlsx` or `Clinic_db.xlsx`) is in the analytics directory.
4. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
5. The dashboard will open automatically in your browser at `http://localhost:8501`.

---

## 📊 Performance & Testing Metrics

Validated through Unit, Integration, System, and User Acceptance Testing (UAT):

| Metric | Result | Target |
| :--- | :---: | :---: |
| **Appointment Processing Accuracy** | `98.7%` | `> 98%` |
| **Treatment Record Consistency** | `100%` | `100%` |
| **Average Dashboard Load Time** | `2.3 seconds` | `< 3 seconds` |
| **Billing Generation Accuracy** | `97.5%` | `> 95%` |
| **Data Integrity (Across All Tables)** | `100%` | `100%` |
| **UAT Task Completion Rate** | `100%` | `100%` |

---

## 🔮 Future Scope

* [ ] **Real-Time Analytics Pipeline:** Connect Streamlit directly to MySQL instead of static CSV/Excel exports.
* [ ] **SMS / Email / Push Notifications:** Automated alerts for appointment confirmations and schedule changes.
* [ ] **Telemedicine & Video Consultation:** Remote consultations and online prescription delivery.
* [ ] **Pharmacy & Inventory Management:** Automated medicine stock tracking and low-inventory alerts.
* [ ] **Mobile Application (Android / iOS):** Cross-platform app for patients and doctors.
* [ ] **Multi-Branch Support:** Centralized administration across multiple hospital locations.

---
Project SCREENSHOT -https://github.com/LikeABoss32/HEALTH_MANAGEMENT_SYSTEM/blob/main/Health%20Analysis%20Dashboard.pdf
