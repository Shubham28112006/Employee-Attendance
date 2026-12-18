# Nexi Payroll — Employee Attendance & Monthly Wage Manager

A responsive attendance tracking and monthly payroll web application built with a single-file frontend (`index.html`) and an optional **Java Spring Boot + MySQL** backend (**Nexi Server**). It multiplies each staff member's payable days by their daily wage in real time, supports both calendar-based and direct numeric entry, generates printable salary slips, and works offline via browser `localStorage` (**Nexi Local**).

## Live Demo

- **Web App (GitHub Pages):** [https://shubham28112006.github.io/Employee-Attendance/](https://shubham28112006.github.io/Employee-Attendance/)
- **Source Repository:** [https://github.com/Shubham28112006/Employee-Attendance](https://github.com/Shubham28112006/Employee-Attendance)

> **Note:** On first load without a connected backend, the app runs in **Nexi Local** mode and stores data separately inside each browser. To sync staff and attendance live across desktop and mobile devices, deploy the Spring Boot + MySQL backend and connect its URL in **Settings & Backup**.

---

## Features

- **Dashboard**
  - Four live KPI cards: *Total Staff*, *Monthly Payroll Total*, *Avg Attendance Rate*, and *Total Payable Days*.
  - Per-employee payroll and attendance bar chart, Quick Actions panel, and a Staff Attendance Summary table with one-click jump to mark attendance.
- **Attendance Tracker (Two Modes)**
  - **Calendar Mode:** Interactive Sun–Sat grid where clicking any date cycles through **Present (`P`)** → **Half-Day (`H`)** → **Absent (`A`)** → **Off (`-`)**, plus bulk buttons (*Mark Unmarked Present*, *Sundays Off*, *Clear Month*).
  - **Quick Entry Mode:** Direct numeric inputs for *Present Days*, *Half-Days (0.5×)*, and *Daily Wage* with automatic *Absent Days* calculation and *Save & Apply to Calendar*.
- **Staff Directory**
  - Add, edit, delete (with confirmation dialog), and search staff by name, role/department, or optional phone number.
- **Payroll & Payslips**
  - Complete monthly summary table with a **Grand Total Payroll** row.
  - Formal **Salary Slip / Payslip** modal with clean `@media print` styling for PDF export, plus **Copy Report**, **Download CSV**, and **Print Full Payroll**.
- **Settings, Server Sync & Backup**
  - Configurable organization name and currency (`₹`, `$`, `€`, `£`, `AED`).
  - Switch between **Nexi Local** (`localStorage`) and a live **Nexi Server** (Spring Boot REST API) URL with **Test & Connect**.
  - Export/import `.json` backups and reset local sample data.
- **Preloaded Sample Data:** Ships with 3 sample employees (*Aarav Patel*, *Meera Sharma*, *Karan Desai*) on first visit in **Nexi Local** mode.

---

## Calculation Formulas

- **Payable Days** = `Present Days + (Half-Days × 0.5)`
- **Total Monthly Pay** = `Payable Days × Daily Wage`
- **Absent Days (Quick Entry)** = `Total Days in Month − Present Days − Half-Days`
