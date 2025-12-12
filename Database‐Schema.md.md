#   Database Schema 

## Entity-Relationship Overview
```
┌─────────┐       ┌─────────┐       ┌─────────────┐
│  User   │───────│ Patient │───────│ Appointment │
└─────────┘  1:1  └─────────┘  1:N  └─────────────┘
     │                                      │
     │ 1:1                                  │ 1:N
     │                                      │
┌─────────┐                           ┌─────────┐
│ Doctor  │                           │ Message │
└─────────┘                           └─────────┘
```

----------


## Core Tables

### 1. `users` (Base User Information)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier |
| `name` | VARCHAR(255) | NOT NULL | Full name |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Login email |
| `password` | VARCHAR(255) | NOT NULL | Hashed password |
| `role` | ENUM('PATIENT','DOCTOR','COUNSELOR') | NOT NULL | User type |
| `phone` | VARCHAR(20) | | Contact number |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Registration date |

**Indexes**: `email` (unique), `role`

---------

### 2. `patients` (Patient-Specific Data)

| Column            | Type                  | Constraints                         | Description            |
|-------------------|-----------------------|-------------------------------------|------------------------|
| `patient_id`      | INT                   | PRIMARY KEY, AUTO_INCREMENT         | Unique ID              |
| `user_id`         | INT                   | FOREIGN KEY → users.user_id, UNIQUE | Reference to base user |
| `age`             | INT                   |                                     | Patient age            |
| `gender`          | ENUM('M','F','Other') |                                     | Gender                 |
| `medical_history` | TEXT                  |                                     | Previous conditions    |

**Relationship**: 1 User → 1 Patient (patients inherit from users)

---

### 3. `doctors` (Doctor-Specific Data)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `doctor_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `user_id` | INT | FOREIGN KEY → users.user_id, UNIQUE | Reference to base user |
| `specialization` | VARCHAR(100) | | Medical specialty |
| `license_no` | VARCHAR(50) | | Medical license number |
| `available` | BOOLEAN | DEFAULT TRUE | Currently accepting patients |
| `bio` | TEXT | | Doctor's profile |

---

### 4. `appointments` (Consultation Bookings)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `appointment_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `patient_id` | INT | FOREIGN KEY → patients.patient_id | Patient booking |
| `doctor_id` | INT | FOREIGN KEY → doctors.doctor_id | Assigned doctor |
| `date_time` | DATETIME | NOT NULL | Scheduled time |
| `status` | ENUM('PENDING','APPROVED','CANCELLED','COMPLETED') | DEFAULT 'PENDING' | Booking status |
| `mode` | ENUM('VIDEO','AUDIO','CHAT') | DEFAULT 'VIDEO' | Consultation type |
| `is_anonymous` | BOOLEAN | DEFAULT FALSE | Anonymous therapy |
| `type` | ENUM('PHYSICAL','MENTAL') | DEFAULT 'PHYSICAL' | Consultation category |
| `notes` | TEXT | | Additional info |

**Indexes**: `patient_id`, `doctor_id`, `date_time`, `status`

---

### 5. `messages` (Consultation Chat)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `msg_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `appointment_id` | INT | FOREIGN KEY → appointments.appointment_id | Related consultation |
| `sender_id` | INT | FOREIGN KEY → users.user_id | Message sender |
| `content` | TEXT | NOT NULL | Original message |
| `translated_content` | TEXT | | Auto-translated version |
| `timestamp` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Sent time |

---

### 6. `support_groups` (Mental Health Communities)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `group_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `name` | VARCHAR(255) | NOT NULL | Group name |
| `description` | TEXT | | Group purpose |
| `created_by` | INT | FOREIGN KEY → users.user_id | Group creator |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Creation date |

---

### 7. `group_memberships` (Group Participants)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `membership_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `group_id` | INT | FOREIGN KEY → support_groups.group_id | Group reference |
| `user_id` | INT | FOREIGN KEY → users.user_id | Member |
| `joined_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Join date |

**Composite Unique**: (`group_id`, `user_id`) - prevents duplicate memberships

---

### 8. `treatment_cases` (Sponsorship Campaigns)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `patient_id` | INT | FOREIGN KEY → patients.patient_id, NOT NULL | Patient needing help |
| `title` | VARCHAR(255) | NOT NULL | Campaign title |
| `description` | TEXT | | Detailed medical need |
| `required_amount` | DECIMAL(12,2) | NOT NULL | Funding goal |
| `collected_amount` | DECIMAL(12,2) | DEFAULT 0.00 | Current donations |
| `medical_report_url` | VARCHAR(500) | | Supporting documents |
| `status` | VARCHAR(50) | DEFAULT 'OPEN' | OPEN, FULLY_FUNDED, CLOSED |
| `supported_by_ngo` | VARCHAR(255) | | Partner NGO name |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Campaign start |
| `deadline` | DATETIME | | Fundraising deadline |

---

### 9. `donations` (Individual Contributions)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `case_id` | INT | FOREIGN KEY → treatment_cases.id, NOT NULL | Funded case |
| `donor_id` | INT | FOREIGN KEY → users.user_id | Donor (nullable if anonymous) |
| `amount` | DECIMAL(12,2) | NOT NULL | Donation amount |
| `donated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Transaction time |
| `transaction_id` | VARCHAR(100) | | Payment gateway reference |
| `anonymous` | BOOLEAN | DEFAULT FALSE | Hide donor identity |
| `message_to_patient` | TEXT | | Optional encouragement |

**Indexes**: `case_id`, `donor_id`, `donated_at`

---

### 10. `medicine_requests` (Medication Needs)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `patient_id` | INT | FOREIGN KEY → patients.patient_id | Requester |
| `medicine_name` | VARCHAR(255) | NOT NULL | Needed medication |
| `quantity` | INT | NOT NULL | Amount needed |
| `dosage` | VARCHAR(100) | | Dosage instructions |
| `location` | VARCHAR(255) | | Delivery address |
| `phone` | VARCHAR(20) | | Contact number |
| `status` | VARCHAR(50) | DEFAULT 'PENDING' | PENDING, FULFILLED, CANCELLED |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Request time |
| `fulfilled_at` | DATETIME | | Delivery completion |
| `fulfilled_by` | INT | FOREIGN KEY → users.user_id | Volunteer/NGO |

---

### 11. `equipment_inventory` (Medical Devices)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `name` | VARCHAR(255) | NOT NULL | Equipment name |
| `type` | VARCHAR(100) | | Category |
| `description` | TEXT | | Details |
| `quantity_available` | INT | DEFAULT 0 | Stock count |
| `location` | VARCHAR(255) | | Storage location |
| `contact_phone` | VARCHAR(20) | | Contact for borrowing |
| `ngo_name` | VARCHAR(255) | | Providing organization |
| `from_ngo` | BOOLEAN | DEFAULT FALSE | NGO-donated flag |
| `provider_id` | INT | FOREIGN KEY → users.user_id | Individual donor |
| `listed_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Added to registry |
| `lendable` | BOOLEAN | DEFAULT TRUE | Available for loan |

---

### 12. `health_guides` (Educational Content)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `guide_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `title` | VARCHAR(255) | NOT NULL | Guide title |
| `category` | VARCHAR(100) | | Topic category |
| `language` | VARCHAR(10) | DEFAULT 'ar' | Content language |
| `region` | VARCHAR(100) | | Target region |
| `image_url` | VARCHAR(500) | | Header image |
| `content` | TEXT | NOT NULL | Guide body (Markdown) |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Publication date |
| `created_by` | INT | FOREIGN KEY → users.user_id | Author |

---

### 13. `webinars` (Online Health Sessions)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `webinar_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `title` | VARCHAR(255) | NOT NULL | Session title |
| `description` | TEXT | | Session details |
| `link` | VARCHAR(500) | | Meeting URL (Zoom, etc.) |
| `scheduled_at` | DATETIME | NOT NULL | Session datetime |
| `host` | VARCHAR(255) | | Speaker name |
| `capacity` | INT | | Max participants |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Added date |
| `created_by` | INT | FOREIGN KEY → users.user_id | Organizer |

---

### 14. `workshops` (In-Person Events)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `workshop_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `title` | VARCHAR(255) | NOT NULL | Event name |
| `description` | TEXT | | Event details |
| `location` | VARCHAR(255) | | Physical venue |
| `event_date` | DATE | NOT NULL | Event date |
| `speaker` | VARCHAR(255) | | Trainer name |
| `capacity` | INT | | Max attendees |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Added date |
| `created_by` | INT | FOREIGN KEY → users.user_id | Organizer |

---

### 15. `medical_missions` (NGO Field Visits)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `mission_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `ngo_id` | INT | | Partner NGO reference |
| `title` | VARCHAR(255) | NOT NULL | Mission name |
| `specialty` | VARCHAR(100) | | Medical focus |
| `location` | VARCHAR(255) | | Target area |
| `start_date` | DATE | | Mission start |
| `end_date` | DATE | | Mission end |
| `details` | TEXT | | Mission description |
| `is_active` | BOOLEAN | DEFAULT TRUE | Currently open |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Added date |

---

### 16. `health_alerts` (Public Warnings)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ID |
| `title` | VARCHAR(255) | NOT NULL | Alert headline |
| `content` | TEXT | NOT NULL | Alert details |
| `severity` | VARCHAR(50) | | LOW, MEDIUM, HIGH, CRITICAL |
| `region` | VARCHAR(100) | | Affected area |
| `published_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | Alert time |
| `is_active` | BOOLEAN | DEFAULT TRUE | Currently relevant |

---

## Database Design Decisions

### ✅ Normalization (3NF)
- No redundant data storage
- Foreign keys maintain referential integrity
- Separate tables for users, patients, doctors (inheritance pattern)

### ✅ Indexing Strategy
- Primary keys auto-indexed
- Foreign keys indexed for JOIN performance
- Composite indexes on frequently queried combinations
- Email field indexed for login queries

### ✅ Data Types
- DECIMAL for money (avoids floating-point errors)
- DATETIME for timestamps (timezone-aware)
- TEXT for large content (guides, descriptions)
- ENUM for fixed-choice fields (status, role)

### ✅ Constraints
- NOT NULL on critical fields
- UNIQUE on emails, foreign key combinations
- DEFAULT values for booleans and timestamps
- ON DELETE CASCADE for dependent records

---

## ERD Diagram
```
User ──1:1── Patient ──1:N── Appointment ──1:N── Message
 │            │
 │            └──1:N── TreatmentCase ──1:N── Donation
 │            │
 │            └──1:N── MedicineRequest
 │
 ├──1:1── Doctor ──1:N── Appointment
 │
 ├──1:N── Equipment
 │
 ├──1:N── HealthGuide
 │
 ├──1:N── Webinar
 │
 ├──1:N── Workshop
 │
 └──1:N── SupportGroup ──1:N── GroupMembership
                        └──1:N── GroupMessage
```

---

## Sample Queries

### Get all open treatment cases with progress
```sql
SELECT 
    tc.id,
    tc.title,
    tc.required_amount,
    tc.collected_amount,
    (tc.collected_amount / tc.required_amount * 100) AS progress_percentage,
    p.user_id,
    u.name AS patient_name
FROM treatment_cases tc
JOIN patients p ON tc.patient_id = p.patient_id
JOIN users u ON p.user_id = u.user_id
WHERE tc.status = 'OPEN'
ORDER BY tc.created_at DESC;
```

### Get doctor's upcoming appointments
```sql
SELECT 
    a.appointment_id,
    a.date_time,
    a.status,
    a.mode,
    u.name AS patient_name,
    p.age
FROM appointments a
JOIN patients p ON a.patient_id = p.patient_id
JOIN users u ON p.user_id = u.user_id
WHERE a.doctor_id = ?
  AND a.date_time > NOW()
  AND a.status = 'APPROVED'
ORDER BY a.date_time ASC;
```

### Get pending medicine requests by region
```sql
SELECT 
    mr.id,
    mr.medicine_name,
    mr.quantity,
    mr.location,
    u.name AS patient_name,
    u.phone
FROM medicine_requests mr
JOIN patients p ON mr.patient_id = p.patient_id
JOIN users u ON p.user_id = u.user_id
WHERE mr.status = 'PENDING'
  AND mr.location LIKE '%Gaza%'
ORDER BY mr.created_at ASC;
```