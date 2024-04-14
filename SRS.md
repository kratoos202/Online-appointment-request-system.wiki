# introduction
this is an Online Doctor Appointment smart web application. This provides a login for both doctors and users. Doctors can register by giving his free timings or the times he is busy and stuff like that, the doctor can log in by giving username and password. The doctor can view the booking request becuase he has the priorety to do that unlike the customers , He can also view the feedback given by the users. 
The users must be registered and log in to book a doctor. The search results will show the list of doctors matching users required filters and he can select one and send a request , the request will be forwarded to admin and admin forward to doctor and if he is available he will send the confirmation request back to admin the admin update the booking request and says confirmed to the users. The users can view the status in the status tab and also he will get the mail saying the booking is Confirmed.
# Actors/ Roles
1. Doctor: Registers and logs in to the system, Sets availability schedule and views booking requests and users feedback.
2. User : Registers and logs in to the system, Searches for doctors based on filters, sends booking requests, and checks booking status.
3. Admin : Manages the booking process by receiving and forwarding requests between users and doctors, Updates booking status and sends confirmation notifications to users.
# Context 
This online doctor appointment system includes user authentication for both doctors and patients. Doctors register their availability, and patients search for doctors based on various criteria. Patients send booking requests, which are managed by the admin. Users receive notifications on booking status and can track progress through a status tab. Feedback from users helps maintain quality.
# Functional Requirements
1. User Registration and Login: Users register with personal details and login securely.
2. Doctor Registration and Login: Doctors register with qualifications, specialty, and login credentials.
3. Doctor Availability Management: Doctors set available time slots and update unavailability.
4. Appointment Booking: Users search, select a doctor, and request an appointment.
5. Appointment Confirmation Process: Admin forwards requests to doctors; confirmation updates sent to users.
6. Feedback Management: Users provide feedback; doctors view feedback.
7. Status Tracking: Users track appointment status (pending, confirmed, canceled).
8. Email Notifications: Automated emails for registration, booking, and confirmation.
9. Security: Secure data transmission and role-based access control.
# Quality Attributes
1.  Make sure the system works smoothly without crashing.
2.  make sure that the system can handle much users and appointments as it is possible.
3.  Keep the system running fast and helpful for the quick appointments booking.
4.  make it easy to use for the users.
5.  Keep user information safe from hackers or untrusted access.
6.  make sure the system is always available for users to book appointments.
7.  Make it easy for developers to fix issues and update the system.
# Constraints
1. Doctors must provide their available and busy timings for booking management.
2. Doctors have priority access to view booking requests and feedback, while users have limited access to these features.
3. Requests are forwarded from users to admins and then to doctors, with confirmation notifactions updates thats sent to users.

