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
