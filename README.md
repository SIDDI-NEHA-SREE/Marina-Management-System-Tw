# 🚤 Marina Management System

A full-stack web application built with **Streamlit** and **Supabase** to streamline marina operations, vessel tracking, dock assignments, billing, compliance violations, and staff management—complete with an interactive analytics dashboard.

---

## ✨ Features

* **📊 Public Analytics Dashboard:**
  * Vessel type distribution breakdown
  * Real-time dock occupancy tracking
  * Revenue trends over time
  * Violations categorized by type
  * Interactive geospatial **Vessel Activity Map**
* **🔐 Role-Protected Operations (Staff Login):**
  * Secure email/password authentication powered by **Supabase Auth**.
  * Session-state management with sidebar login status and one-click logout.
* **⚙️ Core Management Modules:**
  * **Owners (`👥`):** Add, view, update addresses, and remove vessel owners.
  * **Vessels (`⛵`):** Register boats/vessels with capacity, registration numbers, and owner links.
  * **Dockings (`⚓`):** Assign vessels to dock locations, track capacity, and update docking statuses.
  * **Payments (`💰`):** Record docking/service fees along with tax calculations and view transaction logs.
  * **Violations (`🚨`):** Log and monitor marina rule infractions linked to specific vessels.
  * **Staff (`👨‍✈️`):** Manage marina personnel records, roles, and contact information.

---

## 🛠️ Tech Stack

* **Frontend / UI:** [Streamlit](https://streamlit.io/)
* **Backend & Auth:** [Supabase](https://supabase.com/) (PostgreSQL + Supabase Auth)
* **Data Processing:** Pandas
* **Data Visualization:** Plotly

---

## 📂 Project Structure

```text
Marina-Management-System-Tw/
└── MarinaManageentSystem/
    ├── app.py                      # Main Streamlit application & routing
    ├── requirements.txt            # Python dependencies
    ├── .streamlit/
    │   └── secrets.toml            # Supabase credentials (not tracked in Git)
    └── src/
        ├── dashboard/
        │   └── dashboard.py        # Plotly charts and map visualizations
        ├── models/                 # Data models (Owner, Vessel, Docking, Payment, Violation, Staff)
        └── services/               # Supabase CRUD & business logic services
🚀 Installation & Execution
1. Clone the Repository
Bash
git clone [https://github.com/SIDDI-NEHA-SREE/Marina-Management-System-Tw.git](https://github.com/SIDDI-NEHA-SREE/Marina-Management-System-Tw.git)
cd Marina-Management-System-Tw/MarinaManageentSystem
2. Install Dependencies
Ensure you have Python 3.9+ installed, then run:

Bash
pip install streamlit pandas supabase plotly
(Or pip install -r requirements.txt if a requirements file is present.)

3. Configure Supabase Secrets
Create a .streamlit/secrets.toml file inside the MarinaManageentSystem/ directory and add your Supabase project credentials:

Ini, TOML
SUPABASE_URL = "your-supabase-project-url"
SUPABASE_KEY = "your-supabase-anon-or-service-key"
4. Run the Application
Bash
streamlit run app.py
The application will launch locally in your browser at http://localhost:8501.

📖 Usage Guide
View Analytics: Open the app to immediately explore live marina metrics and the vessel map on the Dashboard tab.

Staff Login: Select any management page (Owners, Vessels, Dockings, Payments, Violations, or Staff) from the left sidebar and sign in using your registered Supabase staff email and password.

Manage Records: Use the Action dropdown (Add, View, Update, Delete) at the top of each module to manage marina records.
