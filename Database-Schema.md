
<img width="1608" height="1599" alt="Untitled" src="https://github.com/user-attachments/assets/812e77f1-b972-45fc-a99d-f3a4f87c36f4" />
 Database Schema

Overview
The HealthPal database is designed using MySQL with a relational structure that separates core user authentication from role-specific details (patients, doctors, NGOs) while maintaining referential integrity through foreign keys.

Database name: healthpal_db
 ERD :is in the picture <img width="1608" height="1599" alt="Untitled" src="https://github.com/user-attachments/assets/e2f750d1-1b6d-420c-8b35-d4fd7cc96793" />

*(Recommendation: Create an ERD using tools like draw.io, MySQL Workbench, or Lucidchart based on the tables below, export as PNG/JPG, then upload it here via "Upload files" and update the filename above)*

## Tables Description & Relationships

### 1. users
Central authentication and role management table.

- **Fields**:
  - `user_id` INT AUTO_INCREMENT PRIMARY KEY
  - `name` VARCHAR(100) NOT NULL
  - `email` VARCHAR(100) NOT NULL UNIQUE
  - `password` VARCHAR(255) NOT NULL
  - `role` ENUM('PATIENT', 'DOCTOR', 'DONOR', 'NGO', 'ADMIN') NOT NULL
  - `phone` VARCHAR(20)
  - `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP

- **Relationships**:
  - One-to-One → patients (if role = PATIENT)
  - One-to-One → doctors (if role = DOCTOR)
  - One-to-One → ngos (if role = NGO)
  - One-to-Many → donations (as donor)
  - One-to-Many → medications (donated_by)
  - One-to-Many → equipment (donated_by)
  - One-to-Many → messages (as sender or receiver)

### 2. patients
Additional health information for users with role = PATIENT.

- **Fields**:
  - `patient_id` INT AUTO_INCREMENT PRIMARY KEY
  - `user_id` INT NOT NULL
  - `age` INT
  - `gender` ENUM('M', 'F', 'Other')
  - `medical_history` TEXT

- **Relationships**:
  - One-to-One → users (user_id)
  - One-to-Many → appointments (as patient)
  - One-to-Many → donations (as recipient)

### 3. doctors
Professional details for users with role = DOCTOR.

- **Fields**:
  - `doctor_id` INT AUTO_INCREMENT PRIMARY KEY
  - `user_id` INT NOT NULL
  - `specialization` VARCHAR(100)
  - `license_no` VARCHAR(50)
  - `available` BOOLEAN DEFAULT TRUE
  - `bio` TEXT

- **Relationships**:
  - One-to-One → users (user_id)
  - One-to-Many → appointments (as doctor)

### 4. appointments
Tracks all consultations (virtual or in-person).

- **Fields**:
  - `appointment_id` INT AUTO_INCREMENT PRIMARY KEY
  - `patient_id` INT NOT NULL
  - `doctor_id` INT NOT NULL
  - `date_time` DATETIME NOT NULL
  - `status` ENUM('PENDING','APPROVED','CANCELLED','COMPLETED') DEFAULT 'PENDING'
  - `mode` ENUM('VIDEO','AUDIO','CHAT','IN_PERSON') DEFAULT 'VIDEO'
  - `notes` TEXT

- **Relationships**:
  - Many-to-One → patients
  - Many-to-One → doctors

### 5. medications
Medicine inventory and donation tracking.

- **Fields**:
  - `med_id` INT AUTO_INCREMENT PRIMARY KEY
  - `name` VARCHAR(100) NOT NULL
  - `quantity` INT DEFAULT 0
  - `expiry_date` DATE
  - `donated_by` INT (nullable)
  - `location` VARCHAR(150)
  - `status` ENUM('AVAILABLE','RESERVED','DELIVERED') DEFAULT 'AVAILABLE'

- **Relationships**:
  - Many-to-One → users (donated_by, nullable)

### 6. equipment
Medical equipment registry (wheelchairs, oxygen tanks, etc.).

- **Fields**:
  - `equip_id` INT AUTO_INCREMENT PRIMARY KEY
  - `name` VARCHAR(100) NOT NULL
  - `available` BOOLEAN DEFAULT TRUE
  - `donated_by` INT (nullable)
  - `location` VARCHAR(150)

- **Relationships**:
  - Many-to-One → users (donated_by, nullable)

### 7. donations
Financial sponsorship and donation tracking.

- **Fields**:
  - `donation_id` INT AUTO_INCREMENT PRIMARY KEY
  - `donor_id` INT NOT NULL
  - `patient_id` INT NOT NULL
  - `amount` DECIMAL(10,2) NOT NULL
  - `purpose` VARCHAR(150)
  - `date` DATETIME DEFAULT CURRENT_TIMESTAMP
  - `status` ENUM('PENDING','VERIFIED','USED') DEFAULT 'PENDING'

- **Relationships**:
  - Many-to-One → users (donor_id)
  - Many-to-One → patients (patient_id)

### 8. ngos
Partner organizations and medical missions management.

- **Fields**:
  - `ngo_id` INT AUTO_INCREMENT PRIMARY KEY
  - `user_id` INT NOT NULL
  - `organization_name` VARCHAR(150) NOT NULL
  - `region` VARCHAR(100)
  - `verified` BOOLEAN DEFAULT FALSE

- **Relationships**:
  - One-to-One → users (user_id)

### 9. messages
Chat and asynchronous communication between users.

- **Fields**:
  - `msg_id` INT AUTO_INCREMENT PRIMARY KEY
  - `sender_id` INT NOT NULL
  - `receiver_id` INT NOT NULL
  - `content` TEXT NOT NULL
  - `timestamp` DATETIME DEFAULT CURRENT_TIMESTAMP

- **Relationships**:
  - Many-to-One → users (sender_id)
  - Many-to-One → users (receiver_id)

### 10. health_alerts
Public health notifications and alerts.

- **Fields**:
  - `alert_id` INT AUTO_INCREMENT PRIMARY KEY
  - `title` VARCHAR(150) NOT NULL
  - `description` TEXT
  - `region` VARCHAR(100)
  - `date_posted` DATETIME DEFAULT CURRENT_TIMESTAMP

- **Relationships**: None (standalone broadcast table)

## Notes
- All foreign keys use `ON DELETE CASCADE` or `SET NULL` to maintain data integrity.
- Role-based separation keeps the `users` table clean while allowing extension for specific roles.
- The schema supports all core and implemented features listed in the Home page.