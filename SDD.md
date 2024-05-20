# Table of Contents

1. [Introduction](#Introduction)
 - 1.1 [Purpose](#Purpose)
 - 1.2 [Scope](#Scope)
2. [Class Diagram](#Class-Diagram)
3. [Sequence Diagram](#Sequence-Diagram)
4. [Component Diagram](#Component-Diagram)
5. [Entity-Relationship Diagram (ERD)](#Entity-Relationship-Diagram-(ERD))
6. [External Libraries](#External-Libraries)
7. [Services](#Services)
8. [User Interface](#User-Interface)
 - 8.1 [WireFrame](#WireFrame)
 - 8.2 [Mock-up](#Mock-up)
 - 8.3 [Prototype](#Prototype)

# 1.Introduction <a name="introduction"></a>
The traditional appointment scheduling processes, long waiting times and the complicated task of finding the right doctor is over , If a patient could find the right doctor and schedule an appointment using a mobile application, that might eliminate the challenges of the traditional appointment scheduling processes.

## 1.1 purpose <a name="purpose"></a>
The major objective of this project is to reduce dependence on traditional appointment scheduling procedures by creating "MediCareMate" mobile application that can be used to find specialized doctors, their specifications, and their availability. It can also be used for scheduling an appointment, tracking of ongoing serial number, getting online medical health reports, make payments online. Doctors will be able view their daily schedules, and patients will identify the correct doctor and schedule an appointment with the help of this project.

## 1.2 Scope <a name="Scope"></a>
The Online Appointment System for visiting doctors strives to offer patients a convenient platform to schedule appointments with healthcare professionals. This system will streamline the process of booking appointments, reducing waiting times, and enhancing overall patient experience.

1. Our aim is to ensure that everyone can secure appointments with the appropriate doctor.
2. Individuals can save time when scheduling doctor appointments.
3. Users have the option to receive health tips from online doctors, which can help them in emergency.
----------------------------------------------------------------------------------------------------------------
# 2. Class diagram <a name="class-diagram"></a>

 Explanation

1. User Class:
- Attributes: UserID, FirstName, LastName, Email, Password, Phone, RegistrationDate.
- Methods: getFullName(), register(), login().

2. Doctor Class:
- Attributes: DoctorID, FirstName, LastName, Specialization, Email, Phone, Availability.
- Methods: getFullName(), getAvailableSlots().

3. Appointment Class:
- Attributes: AppointmentID, UserID, DoctorID, AppointmentDate, AppointmentTime, Status, Feedback.
- Methods: schedule(), cancel(), updateStatus().

4. Feedback Class:
- Attributes: FeedbackID, UserID, DoctorID, Rating, Comments, FeedbackDate.
- Methods: submitFeedback(), updateFeedback().


<img width="377" alt="classDiagram" src="https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/adad0540-8aa8-4cff-80b8-63f898f1676c">


Relationships
1. User and Appointment:
- One user can have multiple appointments.
- Represented by the UserID attribute in the Appointment class.
2. Doctor and Appointment:
- One doctor can have multiple appointments.
- Represented by the DoctorID attribute in the Appointment class.
3. User and Feedback:
- One user can provide multiple feedbacks.
- Represented by the UserID attribute in the Feedback class.
4. Doctor and Feedback:
- One doctor can receive multiple feedbacks.
- Represented by the DoctorID attribute in the Feedback class.
----------------------------------------------------------------------------------------------------------------
# 3.Sequence diagram <a name="sequence-diagram"></a>

## Scenario: User Books an Appointment and Provides Feedback

### 1. The user logs in.
### 2. The user searches for a doctor.
### 3. The user books an appointment with the doctor.
### 4. The user attends the appointment.
### 5. The user provides feedback for the doctor after the appointment.

<img width="542" alt="Sequence diagram" src="https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/5ab37754-5df3-438b-ae26-915cd5d983e0">

## Explanation of the Sequence Diagram

### Login Process:

* The User sends a login() request to the System.
* The System verifies the credentials and responds with loginStatus.

### Search for a Doctor:

* The User requests to searchDoctor().
* The System processes the search and returns a doctorList to the User.

### Book an Appointment:

* The User selects a doctor and requests to bookAppointment().
* The System creates an Appointment and sends a createAppointment request.
* The Appointment system confirms the booking by responding with confirmAppointment.
* The System then informs the User with appointmentConfirmation.

### Attend the Appointment:

* On the day of the appointment, the User indicates they attendAppointment().
* The System notifies the Doctor of the appointment.
* (Note: In a real-world scenario, this might involve more detailed steps such as reminders, status updates, etc.)

### Provide Feedback:

* After the appointment, the User provides feedback via giveFeedback().
* The System saves the feedback by sending a saveFeedback request to the Feedback system.
* The Feedback system stores the feedback and responds with confirmFeedback.
* The System then confirms back to the User with feedbackConfirmation.
----------------------------------------------------------------------------------------------------------------
# 4.Component diagram <a name="component-diagram"></a>

## Components and Layers

1. Web Server
2. Controllers
- UserController
- DoctorController
- AppointmentController
- FeedbackController
3. Services
- UserService
- DoctorService
- AppointmentService
- FeedbackService
4. Repositories
- UserRepository
- DoctorRepository

<img width="279" alt="component diagram" src="https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/54cd9c63-52bc-4965-a76f-9c21d4c56e20">

# Another component diagram <a name="component-diagram"></a>
<img width="438" alt="component diagram2" src="https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/a2b6b311-e8d5-414c-8240-af54d0cb96cc">

## Explanation
1- Web Server
* Hosts the Healthcare Web Application, which is the main entry point for users.
Controllers

2- UserController: Handles requests related to user operations.
* DoctorController: Manages requests related to doctor operations.
* AppointmentController: Deals with requests for appointment management.
* FeedbackController: Handles feedback-related requests.

3- Services
* UserService: Contains business logic related to user operations.
* DoctorService: Contains business logic related to doctor operations.
* AppointmentService: Contains business logic for managing appointments.
* FeedbackService: Contains business logic for handling feedback.

4- Repositories
* UserRepository: Handles data access operations for users.
* DoctorRepository: Manages data access

----------------------------------------------------------------------------------------------------------------
# 5.Entity-Relationship Diagram (ERD) <a name="Entity-Relationship-Diagram-(ERD)"></a>
![image27](https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/e2bc4a85-b4f7-4cb4-a0b0-a4d53ca38218)

----------------------------------------------------------------------------------------------------------------
# 6.External Libraries <a name="External-Libraries"></a>
1. Frontend Frameworks:
- React.js: A JavaScript library for building user interfaces, maintained by Facebook. It's known for its component-based architecture and efficient rendering.
- Angular: A platform and framework for building single-page client applications using HTML and TypeScript. Developed and maintained by Google.
- Vue.js: A progressive JavaScript framework for building UIs, often praised for its simplicity and ease of integration.
2. Backend Frameworks:
- Express.js: A minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.
- Django: A high-level Python web framework that encourages rapid development and clean, pragmatic design. It's known for its built-in admin interface and ORM.
- Spring Boot: An opinionated framework for building production-ready Spring applications quickly. It simplifies the development of Java-based web applications.
3. Real time communication:
- Socket.IO: A popular library that enables real-time bidirectional event-based communication between clients and servers using WebSockets, Provides features like room support, broadcasting to multiple sockets, and automatic reconnection.
- Web Real Time Communication : A free, open-source project that enables peer-to-peer communication between browsers, Allows for real-time audio, video, and data transfer without the need for plugins.
----------------------------------------------------------------------------------------------------------------
# 7.Services <a name="Services"></a>
1. Appointment Service:
- Manages the booking and scheduling of appointments between users and doctors, Allows users to search for available doctors based on various criteria (specialty, location, availability), Handles the process of sending appointment requests to doctors and confirming appointments.
2. Doctor Service:
- Handles doctor registration and profile management, Allows doctors to set their availability schedule and update their profile information, Provides functionality for doctors to view and manage booking requests and user feedback.
3. Email Service:
- Sends automated email notifications to users for registration confirmation, appointment booking, and appointment confirmatio, Integrates with SMTP servers or third-party email APIs (like SendGrid, Amazon SES).
4. Feedback Service: 
- Manages the collection and storage of feedback provided by users about their appointments with doctors, Allows users to submit feedback and ratings for doctors they have visited, Provides doctors with the ability to view and respond to user feedback.
5. Notification Service:
- Sends real time notifications to users and doctors about appointment updates, changes, and reminders.
6. Search Service:
- Provides search functionality for users to find doctors based on various filters such as specialty, location, availability, and user ratings.

----------------------------------------------------------------------------------------------------------------
# 8. User Interface <a name="User-Interface"></a>
### 8.1 WireFrame <a name="WireFrame"></a>
![image](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/40cf3bde-2f27-46a3-b3fd-c1616e1bca94)
![image](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/6a995b4d-09c1-4971-97a5-033542e6d103)
![image](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/b8a2eecd-7a15-4d8f-bb52-36d2dbf7d655)
![image](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/8f760a97-52ed-4e88-b0b6-5c09d8c1040a)
![Screenshot 2024-05-17 144352](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/8ce1f84d-1792-4565-b144-e42c520fbd77)

### 8.2 Mock-up <a name="Mock-up"></a>
 ![Screenshot 2024-05-19 224651](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/727f79be-6a25-4874-9997-02d712151c64) 
 ![Screenshot 2024-05-19 224719](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/5badc765-3855-47d0-a762-6c3591824861)
 ![Screenshot 2024-05-19 224819](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/ff223bdc-9a81-4295-a494-3da562634d77)
 ![Screenshot 2024-05-19 224836](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/75d324fc-20dc-4058-9012-f5eb48e4261b)
 ![Screenshot 2024-05-19 224851](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/328e4dd8-ffc2-4845-8fff-0bcbd2ed47b3)
### 8.3 Prototype <a name="Prototype"></a>
 https://www.figma.com/proto/nCZ0o9899BSsndGSi1nICj/Dokterian---Doctor-Appointment-Mobile-App-(Community)?node-id=103-143&t=tYYQPE873ZPg88NL-1&scaling=scale-down&page-id=102%3A148&starting-point-node-id=103%3A143&show-proto-sidebar=1