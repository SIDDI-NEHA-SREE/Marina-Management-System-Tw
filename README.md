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
