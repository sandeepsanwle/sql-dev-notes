# 🏥 Hospital Management Database

**Level:** Intermediate
**Concepts:** M:N relationships, scheduling, medical history, constraints.

## ER Diagram

```mermaid
erDiagram
    PATIENT ||--o{ APPOINTMENT : books
    DOCTOR  ||--o{ APPOINTMENT : attends
    DOCTOR  }o--|| DEPARTMENT : "works in"
    PATIENT ||--o{ PRESCRIPTION : receives
    APPOINTMENT ||--o{ PRESCRIPTION : results_in
    PRESCRIPTION }o--o{ MEDICINE : includes

    PATIENT { int patient_id PK }
    DOCTOR  { int doctor_id PK
              int department_id FK }
    APPOINTMENT { int appt_id PK
                  int patient_id FK
                  int doctor_id FK
                  timestamp scheduled_at
                  string status }
```

## Schema (DDL)

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL
);

CREATE TABLE doctors (
    doctor_id     INT PRIMARY KEY,
    name          VARCHAR(120) NOT NULL,
    department_id INT REFERENCES departments(department_id),
    specialization VARCHAR(80)
);

CREATE TABLE patients (
    patient_id    INT PRIMARY KEY,
    name          VARCHAR(120) NOT NULL,
    dob           DATE,
    phone         VARCHAR(20),
    blood_group   VARCHAR(5)
);

CREATE TABLE appointments (
    appt_id       INT PRIMARY KEY,
    patient_id    INT NOT NULL REFERENCES patients(patient_id),
    doctor_id     INT NOT NULL REFERENCES doctors(doctor_id),
    scheduled_at  TIMESTAMP NOT NULL,
    status        VARCHAR(20) DEFAULT 'scheduled'
                   CHECK (status IN ('scheduled','completed','cancelled','no_show')),
    UNIQUE (doctor_id, scheduled_at)        -- a doctor can't be double-booked
);

CREATE TABLE prescriptions (
    prescription_id INT PRIMARY KEY,
    appt_id        INT NOT NULL REFERENCES appointments(appt_id),
    notes          TEXT,
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE medicines (
    medicine_id   INT PRIMARY KEY,
    name          VARCHAR(120) NOT NULL,
    unit          VARCHAR(20)
);

CREATE TABLE prescription_items (
    prescription_id INT REFERENCES prescriptions(prescription_id),
    medicine_id     INT REFERENCES medicines(medicine_id),
    dosage          VARCHAR(60),
    PRIMARY KEY (prescription_id, medicine_id)
);

CREATE INDEX idx_appt_patient ON appointments(patient_id, scheduled_at);
CREATE INDEX idx_appt_doctor ON appointments(doctor_id, scheduled_at);
```

## Sample Queries

```sql
-- 1. A doctor's schedule for today
SELECT a.scheduled_at, p.name AS patient, a.status
FROM appointments a JOIN patients p ON p.patient_id = a.patient_id
WHERE a.doctor_id = 7 AND a.scheduled_at::date = CURRENT_DATE
ORDER BY a.scheduled_at;

-- 2. Appointments per department this month
SELECT d.name, COUNT(*) AS appts
FROM appointments a
JOIN doctors doc ON doc.doctor_id = a.doctor_id
JOIN departments d ON d.department_id = doc.department_id
WHERE a.scheduled_at >= date_trunc('month', CURRENT_DATE)
GROUP BY d.name ORDER BY appts DESC;

-- 3. Patient medical history (appointments + prescriptions)
SELECT a.scheduled_at, doc.name AS doctor, pr.notes
FROM appointments a
JOIN doctors doc ON doc.doctor_id = a.doctor_id
LEFT JOIN prescriptions pr ON pr.appt_id = a.appt_id
WHERE a.patient_id = 42 ORDER BY a.scheduled_at DESC;

-- 4. No-show rate per doctor
SELECT doctor_id,
       AVG(CASE WHEN status='no_show' THEN 1.0 ELSE 0 END) AS no_show_rate
FROM appointments GROUP BY doctor_id;
```

## Optimization Tips

- `UNIQUE (doctor_id, scheduled_at)` prevents double-booking at the DB level.
- Index `(patient_id, scheduled_at)` and `(doctor_id, scheduled_at)` for the two main access patterns.
- For overlapping-time prevention (not just exact slots), use PostgreSQL **exclusion constraints** with `tstzrange` + GiST.
- Archive old appointments to keep the hot table small.

## Extend It

- Add `rooms`, `billing/invoices`, `lab_tests`, `nurses`, and shift scheduling.
- Add row-level security so doctors see only their patients.
