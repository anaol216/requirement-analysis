# Requirement Analysis in Software Development

This repository explores the concept of **Requirement Analysis** in the Software Development Lifecycle (SDLC).  
It explains its importance, key activities, different types of requirements, and provides practical examples such as use case diagrams and acceptance criteria for a booking management project.

---

## What is Requirement Analysis?

Requirement Analysis is the process of identifying, gathering, analyzing, and documenting the needs and expectations of stakeholders for a software project.  
It ensures that the final product meets business objectives and user requirements.  

🔑 **Importance in SDLC**:  
- Serves as the foundation for design, development, and testing.  
- Prevents costly changes later in the lifecycle.  
- Improves communication between stakeholders and developers.  

---

## Why is Requirement Analysis Important?

1. **Clarity of Scope**  
   - Defines what the system should and should not do, reducing misunderstandings.  

2. **Minimizes Project Risks**  
   - Identifies potential risks early by understanding stakeholder needs clearly.  

3. **Improves Quality of Software**  
   - Ensures that the system aligns with business goals and satisfies end-user expectations.  

---

## Key Activities in Requirement Analysis

- **Requirement Gathering** → Collecting requirements from stakeholders.  
- **Requirement Elicitation** → Using techniques like interviews, surveys, or workshops to uncover hidden needs.  
- **Requirement Documentation** → Writing Software Requirement Specification (SRS) for reference.  
- **Requirement Analysis and Modeling** → Creating models (e.g., use case diagrams) to understand requirements.  
- **Requirement Validation** → Ensuring requirements are correct, complete, and aligned with business goals.  

---

## Types of Requirements

### 🔹 Functional Requirements
Define **what the system should do**.  
Example (Booking Management System):  
- The system should allow users to create, view, and cancel bookings.  
- The system should send email confirmations after successful booking.  
- Admins should be able to view and manage all bookings.  

### 🔹 Non-functional Requirements
Define **how the system should behave**.  
Example (Booking Management System):  
- The system should support up to 500 concurrent users.  
- The system should respond to user actions within 2 seconds.  
- The system must comply with GDPR for data privacy.  

---

## Use Case Diagrams

**Use Case Diagrams** visually represent interactions between users (actors) and the system (use cases).  
They help stakeholders understand system functionality at a high level.  

📌 Example: Booking Management System  

![Use Case Diagram](./alx-booking-uc.png)  

Actors:  
- User (Customer)  
- Admin  

Use Cases:  
- Make Booking  
- Cancel Booking  
- View Booking  
- Manage Bookings  

---

## Acceptance Criteria

**Acceptance Criteria** define the conditions that must be met for a requirement to be accepted by stakeholders.  
They ensure clarity, avoid ambiguity, and act as a checklist during testing.  

📌 Example: *Checkout Feature in Booking System*  

- User must be able to add selected booking to the checkout.  
- System must display total price, taxes, and discounts.  
- Payment must be processed securely (via credit card, PayPal, etc.).  
- Confirmation message/email should be sent after successful payment.  

---
