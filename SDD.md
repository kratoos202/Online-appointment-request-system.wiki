# Scope
The Online Appointment System for visiting doctors strives to offer patients a convenient platform to schedule appointments with healthcare professionals. This system will streamline the process of booking appointments, reducing waiting times, and enhancing overall patient experience.
1. Log In: Users can securely log in to their accounts using the credentials they have registered.
2. Log out: Users have the option to log out of their accounts in order to safeguard their data.
3. Appointment: Users can schedule appointments with their preferred doctors.
4. Doctor Arrival and Departure time: The system will record the arrival and departure times of doctors. Users will be notified at these times.
5. Ongoing Serial Numbers: Users will receive notifications regarding the current queue status and their estimated turn.
6. Review of Doctors: Users can submit reviews for doctors by leaving comments about their experiences.
7. Doctor and Patient Info: Information regarding doctors and patients will be securely stored for future reference.

# Goals
1. Our aim is to ensure that everyone can secure appointments with the appropriate doctor.
2. Individuals can save time when scheduling doctor appointments.
3. Users have the option to receive health tips from online doctors, which can help them in emergency.

# External Libraries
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

# Services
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

# Requirements

## Functional Requirements

#### User view:
1. As a user, I want to see the doctor’s review and the doctor’s details so that I can get the best doctor according to patient demand.
Confirmation:
- Users have two options to share their experience and read others’ experience.
- Users can see the doctor’s details where the doctor got the MBBS degree, how many postgraduation degrees the doctor has, and what the doctor specializes in.
- Users see the star mark as a review of the doctor and the most popular doctor at the top of the screen of their search specialization.

2. As a user, I want to get an appointment with the doctors and get a serial for an investigation at the hospital so that i can save my time.
Confirmation:
- Users must send requests to get appointments with only one name for that doctor and get a serial number.
- Users can see the ongoing serial number and see the doctor’s arrival time and exit time.
- Users can see the investigation prices of hospitals and get an appointment for investigation.
- Users get their reports online by mail.
- Users can pay on online method.

3. As a user, I want to cancel my previous appointment if needed so that others can get that serial.
confirmation:
- Users also can apply for the next appointment at any time.
- The user can log out and clear his all history.

#### Doctor’s view:
1. As a doctor, I want to see the patient’s details and previous reports and comments on the patient so that I can give a better treatment to the patient.
Confirmation:
- The doctor has two options to share their patient review and read others’ reviews of the patients.
- A doctor can see the patient’s investigation report.
- The doctor set their profiles.

## Non Functional Requirements

#### Performance Requirements:

- The system must not accumulate high numbers of users without any fault.
- Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

####  Security Requirements:

- System will use secure database.
- Normal users can just read or write information but they can not edit or modify existing information.

#### Error Handling:

- OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

#### Safety Requirements:

- System use must not cause any harm to human users.
