# Exo 1 - Hospital Management System  - Adem Ben Njima


## Task 1: Basic Class Diagram (3 classes)

```mermaid
classDiagram
    class Patient {
        -int id
        -String name
        -String password
        -String email
        +postProblem()
        +payPrescription()
        +viewPrescription()
    }

    class Doctor {
        -int id
        -String name
        -String password
        -String specialty
        +reviewProblem()
        +createPrescription()
        +receivePayment()
    }

    class Organizer {
        -int id
        -String name
        -String password
        -String role
        +readProblem()
        +consultDoctor()
        +sendPrescription()
        +forwardPayment()
        +maintainDatabase()
        +issueMemberCredentials()
    }

    Patient "1..*" -- "1" Organizer : submits problem to
    Organizer "1" -- "1..*" Doctor : consults
    Organizer "1" -- "1..*" Patient : sends prescription to
```

---

## Task 2: Complete Class Diagram (6 classes) + Sequence Diagram

### Class Diagram

```mermaid
classDiagram
    class User {
        <<abstract>>
        -int id
        -String name
        -String password
        +login()
        +logout()
    }

    class Patient {
        -String email
        -String phone
        +postProblem()
        +payPrescription()
        +viewPrescription()
    }

    class Doctor {
        -String specialty
        -String licenseNumber
        +reviewProblem()
        +createPrescription()
        +receivePayment()
    }

    class Organizer {
        -String role
        +readProblem()
        +consultDoctor()
        +sendPrescription()
        +forwardPayment()
        +maintainDatabase()
        +issueMemberCredentials()
    }

    class HealthProblem {
        -int id
        -String description
        -String status
        -DateTime submittedAt
        +submit()
        +updateStatus()
    }

    class Prescription {
        -int id
        -String content
        -DateTime createdAt
        +create()
        +send()
    }

    class Payment {
        -int id
        -float amount
        -DateTime paidAt
        -PaymentType type
        +process()
    }

    class PaymentType {
        <<enumeration>>
        CHECK
        CASH
        CREDIT_CARD
    }

    User <|-- Patient
    User <|-- Doctor
    User <|-- Organizer

    Patient "1" -- "0..*" HealthProblem : submits
    HealthProblem "1" -- "0..1" Prescription : leads to
    Doctor "1" -- "0..*" Prescription : creates
    Prescription "1" -- "1" Payment : requires
    Patient "1" -- "0..*" Payment : makes
    Organizer "1" -- "0..*" HealthProblem : manages
    Organizer "1" -- "0..*" Payment : forwards
    Payment -- PaymentType : uses
```

### Sequence Diagram: Patient submits problem, receives prescription, and pays

```mermaid
sequenceDiagram
    actor P as Patient
    participant O as Organizer
    participant D as Doctor
    participant Sys as System

    P->>Sys: Submit health problem
    Sys->>O: Notify new problem
    O->>O: Read problem details
    O->>D: Forward problem for consultation
    D->>D: Review problem
    D->>Sys: Create prescription
    Sys->>O: Notify prescription ready
    O->>P: Send prescription
    P->>Sys: Make payment (check/cash/card)
    Sys->>O: Notify payment received
    O->>D: Forward payment
```

---

## Task 3: System Sequence Diagrams

### 1. Patient Registration

```mermaid
sequenceDiagram
    actor O as Organizer
    participant Sys as System
    actor P as Patient

    O->>Sys: createMember(name, email)
    Sys->>Sys: Generate ID and password
    Sys->>Sys: Save to database
    Sys-->>O: Confirm member created
    O->>P: Send member ID and password
    P->>Sys: Login with credentials
    Sys-->>P: Access granted
```

### 2. Full Consultation Flow

```mermaid
sequenceDiagram
    actor P as Patient
    participant Sys as System
    participant O as Organizer
    participant D as Doctor

    P->>Sys: Login
    P->>Sys: postProblem(description)
    Sys->>Sys: Save HealthProblem (status: pending)
    Sys->>O: Notify new problem
    O->>Sys: readProblem(problemId)
    Sys->>Sys: Update status to in-review
    O->>D: consultDoctor(problemId)
    D->>Sys: reviewProblem(problemId)
    D->>Sys: createPrescription(problemId, content)
    Sys->>Sys: Save Prescription with timestamp
    Sys->>Sys: Update HealthProblem status to resolved
    Sys->>O: Notify prescription ready
    O->>Sys: sendPrescription(patientId, prescriptionId)
    Sys->>P: Deliver prescription
```

### 3. Payment Processing

```mermaid
sequenceDiagram
    actor P as Patient
    participant Sys as System
    participant O as Organizer
    participant D as Doctor

    P->>Sys: selectPaymentMethod(type)
    alt Cash
        P->>Sys: submitCashPayment(amount)
    else Check
        P->>Sys: submitCheckPayment(checkNumber, amount)
    else Credit Card
        P->>Sys: submitCardPayment(cardDetails, amount)
        Sys->>Sys: Validate card
    end
    Sys->>Sys: Record payment with timestamp
    Sys-->>P: Payment confirmed
    Sys->>O: Notify payment received
    O->>Sys: forwardPayment(doctorId, amount)
    Sys->>D: Payment forwarded
    Sys-->>O: Transfer confirmed
```

---

## Reflection Questions

**1. How would you handle a patient consulting multiple doctors?**
The current model already supports this through the Organizer, who can forward a single HealthProblem to multiple doctors. If we wanted direct multi-doctor consultations, we could add a many-to-many relationship between HealthProblem and Doctor.

**2. Should prescriptions be reusable?**
No, each prescription is tied to a specific health problem. But a doctor could reference a previous prescription when creating a new one, which could be modeled with a self-referencing association on Prescription.

**3. What design pattern fits the payment system?**
The Strategy pattern: each payment type (Cash, Check, CreditCard) would implement a common interface with a `process()` method, so the system handles different methods without changing its core logic.

**4. How do you ensure data integrity for payments?**
Database transactions ensure that recording and forwarding happen atomically. If one step fails, everything rolls back. Validation checks on amounts and status prevent inconsistencies.