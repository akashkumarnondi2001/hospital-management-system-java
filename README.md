# 🏥 Hospital Management System (Java Swing Desktop App)

A full-featured desktop **Hospital Management System** built in **Java** using **Java Swing** (Apache NetBeans GUI Builder) and relational database integration. Designed with an intuitive multi-window interface, the application streamlines hospital workflows from staff login to patient records, doctor scheduling, treatments, and prescriptions.

---

### ✨ Core Modules & Screens

* **`Splash.java` & `Login.java`:** Application startup splash screen followed by secure user authentication for hospital staff/administrators.
* **`Menu.java` & `Dashboard.java`:** Central navigation hub and overview dashboard providing quick access to all hospital management modules and summary metrics.
* **`Patients.java`:** Register new patients, update demographic/medical records, and search existing patient profiles.
* **`Doctor.java`:** Manage doctor profiles, specializations, contact details, and availability.
* **`Appointment.java`:** Schedule, update, and track patient appointments with assigned doctors.
* **`Treatments.java`:** Record medical diagnoses, treatment procedures, and associated costs.
* **`Prescriptions.java`:** Generate and manage patient prescriptions linked to treatments and attending doctors.

---

### 🛠️ Tech Stack & Tools

* **Language:** Java (JDK 8+)
* **GUI Framework:** Java Swing / AWT (built with Apache NetBeans `.form` GUI Designer)
* **Architecture:** Event-driven desktop architecture with modular `JFrame` forms
* **Database Connectivity:** JDBC (`java.sql`) *(ensure your MySQL/database driver `.jar` is added to project libraries)*

---

### 📂 Project Structure

```text
├── HospitalManagementSystem.java   # Main application entry point
├── Splash.java / .form             # Startup loading screen
├── Login.java / .form              # Staff authentication window
├── Menu.java / .form               # Main navigation menu
├── Dashboard.java / .form          # Hospital overview dashboard
├── Patients.java / .form           # Patient CRUD management
├── Doctor.java / .form             # Doctor directory & management
├── Appointment.java / .form        # Appointment scheduling
├── Treatments.java / .form         # Treatment & diagnosis records
└── Prescriptions.java / .form      # Prescription generation & tracking
```

---

### 🚀 How to Run

1. Clone or download the repository:
   ```bash
   git clone https://github.com
   ```
2. Open **Apache NetBeans IDE** (recommended so `.form` GUI layouts load properly) and import/open the project folder.
3. Add your **JDBC Connector `.jar`** (e.g., `mysql-connector-j`) to the project's **Libraries** if using a database, and update your database connection credentials in the source code.
4. Run **`HospitalManagementSystem.java`** (or `Splash.java`) to launch the desktop application.
