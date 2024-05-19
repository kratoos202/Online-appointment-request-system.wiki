# Table of Contents
1. [introduction](#introduction)
2. [Actors/ Roles](#Actors/Roles)
3. [Context diagram](#Context-diagram)
4. [Use case diagram](#Use-case-diagram)
  - [Use Case diagram schedule](#Use-Case-diagram-schedule)
  - [Use Cases for User](#Use-Cases-for-User)
  - [Use Cases for Doctor](#Use-Cases-for-Doctor)
  - [Interactions Summary](#Interactions-Summary)
5. [Requirements](#Requirements)
  - [Functional Requirements](#Functional-Requirements)
  - [Non Functional Requirements](#Non-Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [Constraints ](#Constraints)
8. [Assumptions ](#Assumptions )

#  Introduction <a name="introduction"></a>
this is an Online Doctor Appointment smart web application. This provides a login for both doctors and users. Doctors can register by giving his free timings or the times he is busy and stuff like that, the doctor can log in by giving username and password. The doctor can view the booking request becuase he has the priorety to do that unlike the customers , He can also view the feedback given by the users. 
The users must be registered and log in to book a doctor. The search results will show the list of doctors matching users required filters and he can select one and send a request , the request will be forwarded to doctor and if he is available he will send the confirmation request back to the user and the system will update the booking request and says confirmed to the users. The users can view the status in the status tab and also he will get the mail saying the booking is Confirmed.

# Actors/Roles <a name="Actors/Roles"></a>
1. Doctor: Registers and logs in to the system, Sets availability schedule and views booking requests and update booking status and users feedback.
2. User : Registers and logs in to the system, Searches for doctors based on filters, sends booking requests, see other users feedback, and checks booking status.

# Context diagram <a name="Context-diagram"></a>
 ![image](https://github.com/kratoos202/Online-appointment-request-system/assets/163130603/03f5776e-6d6a-4d0f-816d-93f0f77225c3)

# Use case diagram <a name="Use-case-diagram"></a>
 ![case dia](https://github.com/kratoos202/Online-appointment-request-system/assets/165022627/14d8b255-d5a9-4c23-949b-08164befb96a)


# Use Case diagram schedule <a name="Use-Case-diagram-schedule"></a>
### Actors
1. User: Individuals using the system to book appointments with doctors.
2. Doctor: Medical professionals who manage their availability and appointments.

### Use Cases for User <a name="Use-Cases-for-User"></a>
|Use Case             |Description                                                                                           |
|---------------------|------------------------------------------------------------------------------------------------------|
|**Search on Doctors**|Users search for doctors based on various criteria such as specialization, location, and availability.|
|**Send Booking Requests**|Users send appointment booking requests to selected doctors.                                      |
|**User Feedback**    |Users provide feedback on their experience with the doctors or the booking system                     |
|**Register & Log In**  |Users create an account and log in to access personalized services like booking appointments.         |
|**Check Booking Status**|Users check the status of their appointment requests, including confirmations and cancellations.   |

### Use Cases for Doctor <a name="Use-Cases-for-Doctor"></a>
|Use Case             |Description                                                                                           |
|---------------------|------------------------------------------------------------------------------------------------------|
|**Set Schedule**     |Doctors set their availability schedules in the system.                                               |
|**Update Booking Status**|Doctors update the status of booking requests (e.g., accept, reject, reschedule).                 |
|**Check Booking Status**|Doctors review the status of all incoming booking requests.                                        |


### Interactions Summary <a name="Interactions-Summary"></a>
- User Interactions: Search for doctors, send booking requests, provide feedback, register and log in, check booking status.
- Doctor Interactions: Set schedule, update booking status, check booking status.


# Requirements <a name="Requirements"></a>

## Functional Requirements <a name="Functional-Requirements"></a>

User view:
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

Doctor’s view:
1. As a doctor, I want to see the patient’s details and previous reports and comments on the patient so that I can give a better treatment to the patient.
Confirmation:
- The doctor has two options to share their patient review and read others’ reviews of the patients.
- A doctor can see the patient’s investigation report.
- The doctor set their profiles.

## Non Functional Requirements <a name="Non-Functional-Requirements"></a>

Performance Requirements:

- The system must not accumulate high numbers of users without any fault.
- Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

Security Requirements:

- System will use secure database.
- Normal users can just read or write information but they can not edit or modify existing information.

Error Handling:

- OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

Safety Requirements:

- System use must not cause any harm to human users.

# Quality Attributes <a name="Quality-Attributes"></a>
1.  Make sure the system works smoothly without crashing.
2.  make sure that the system can handle much users and appointments as it is possible.
3.  Keep the system running fast and helpful for the quick appointments booking.
4.  make it easy to use for the users.
5.  Keep user information safe from hackers or untrusted access.
6.  make sure the system is always available for users to book appointments.
7.  Make it easy for developers to fix issues and update the system.

# Constraints <a name="Constraints"></a>
1. Doctors must provide their available and busy timings for booking management.
2. Doctors have priority access to view booking requests and feedback, while users have limited access to these features.
3. Requests are forwarded from users to admins and then to doctors, with confirmation notifactions updates thats sent to users.

# Assumptions <a name="Assumptions"></a>
1. it is available 24/7 
2. it supports all devices systems such as (ios,android or windows)
3. Each user must have a valid user id and password
