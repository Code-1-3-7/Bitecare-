# BITECARE+ — Animal Bite Treatment Center Management System

**Clinic:** Dr. Care Animal Bite Center – Bago City, Negros Occidental, Philippines  
**Tech Stack:** Java 17+ | Java Swing | SQLite + JDBC (`sqlite-jdbc`) | Maven | JUnit 5

---

## 1. Authorized User Roles (Strictly Two Roles)

Per the official BITECARE+ Software Requirements Specification (SRS), the system enforces **exact two-role access control** in both the application service layer (`AccessControl`) and the UI:

| Role | Demo Username | Demo Password | Dashboard & Responsibilities |
|------|--------------|---------------|------------------------------|
| **Clinic Clerk** | `clerk` | `clerk123` | Patient Registration, Patient Registry (Search/Filter/Sort/Update), Appointments & Live Queue, Billing & Payments + Receipt Printing, DSA Lab |
| **Nurse** | `nurse` | `nurse123` | Clinical Overview, Live Patient Queue, Medical & Wound Assessments, Multi-Incident Management, Vaccination & Treatment Records, Vaccine Stock Monitoring, Scheduling & Follow-ups, Referrals, DSA Lab |

No Administrator, Owner, Physician, Manager, or Super Administrator roles exist in this application.

---

## 2. How to Build and Run

### Option A: Using an IDE (IntelliJ IDEA, NetBeans, or Eclipse)
1. Install **Java 17 (JDK 17 or later)** and **Maven 3.8+**.
2. Extract `BITECARE_PLUS.zip`.
3. Open the `BITECARE_PLUS` folder as a **Maven Project**.
4. Allow Maven to download `sqlite-jdbc` and `junit-jupiter`.
5. Run `src/main/java/com/bitecare/Main.java`.

### Option B: Terminal / Command Line
```bash
# 1. Navigate to the project folder
cd BITECARE_PLUS

# 2. Run automated tests
mvn test

# 3. Build the executable fat JAR
mvn clean package

# 4. Run the application
java -jar target/bitecare-plus-1.0.0-executable.jar
```

Or use the included launch scripts:
- **Windows:** double-click `run.bat`
- **Linux / macOS:** run `chmod +x run.sh && ./run.sh`

---

## 3. Data Structures & Algorithms Implemented (`com.bitecare.dsa`)

| DSA Topic | Implementation Class | Real Application Usage |
|-----------|---------------------|------------------------|
| **Queue (FIFO)** | `PatientAssessmentQueue` | Custom linked-node FIFO queue managing patients awaiting clinical assessment |
| **ArrayList** | `java.util.ArrayList` | Dynamic collections for patient registry, search results, billing, and schedules |
| **HashMap** | `RecordHashMap<K, V>` | Custom separate-chaining hash table with dynamic rehashing for O(1) lookup by `Patient ID` and `Incident ID` |
| **LinkedList** | `ClinicalHistoryLinkedList<T>` | Custom doubly-linked list for forward/reverse chronological traversal of vaccination history |
| **Searching** | `SearchAlgorithms` | Binary Search (`O(log n)`) by Patient ID, Linear Search (`O(n)`) by Name/Contact, Duplicate Patient Detector |
| **Sorting** | `SortAlgorithms` | Stable Merge Sort (`O(n log n)`) and Quick Sort for patients, appointments, and vaccination schedules |

Both dashboards include an interactive **DSA Verification Lab** tab that executes all 6 structures/algorithms on live SQLite records.

---

## 4. Database & Security Notes

- **Database Location:** `database/bitecare.db` (auto-created and seeded with fictional sample patients on first run if deleted).
- **Multi-Incident Architecture:** Each patient has one permanent `Patient ID` (`PT-YYYY-NNNN`), which can link to multiple independent `Incident ID`s (`INC-YYYY-NNNN`) and `Visit ID`s (`VIS-YYYY-NNNN`). Returning patients never overwrite earlier bite incidents or mix vaccination doses.
- **Security Limitations:** This is a local desktop SQLite application. While passwords are salted and hashed with SHA-256, SQLite prepared statements prevent SQL injection, and audit logs track key actions, a local SQLite file does **not** provide encrypted-at-rest storage or multi-workstation concurrent synchronization. Production multi-terminal deployment would require a client-server RDBMS (e.g., PostgreSQL) over TLS with full Philippine Data Privacy Act (RA 10173) controls.


## 5. Patient Intake Enhancements (Updated Source)

The Clinic Clerk Patient Registration screen now captures:
- Separate first, middle, and last names plus suffix (while retaining the legacy `full_name` field).
- Date of birth with calculated age and conditional guardian section for patients under 18.
- PWD status and optional PWD ID number.
- Guardian name, relationship, and contact number.
- Structured emergency contact name, relationship, and number.
- Privacy notice acknowledgment and acknowledgment timestamp.
- Patient ID remains automatically generated.

The SQLite startup migration adds the new patient columns to existing databases using `ALTER TABLE` and backfills first/last-name values where possible. Existing patient, incident, visit, billing, and clinical records are not intentionally deleted or recreated.

**Bite incident separation:** Date of bite/exposure and animal/exposure details remain in the separate `bite_incidents` record, not the permanent patient demographic record. The existing Nurse workflow is responsible for creating and clinically classifying incidents. This preserves the existing role restriction that prevents Clinic Clerks from recording clinical incident assessments.


## Billing & Payment Management
The Clerk Billing panel now includes collection summaries, searchable/filterable transaction history, patient and linked-visit billing, a SQLite-backed editable service-fee catalog, discounts/exemptions, initial/partial/full payments, and receipt printing. Unpaid balances are informational and must not prevent registration, queueing, clinical assessment, or vaccination. See `documentation/BILLING_PAYMENT_UPDATE.md` for update details and verification limits.
