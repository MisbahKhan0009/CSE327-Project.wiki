![NSU Logo](https://i.ibb.co.com/gVNMdYy/North-South-University-01.png)

***
<div style="text-align: center;">

# Software Requirements Specification 

**Hotel Management System**  


</div>

<div style="page-break-after: always;"></div>

***
# Team members
| ID           | Name            | Section   |
|--------------|-----------------|-----------|
| 2132089642   | Md. Misbah Khan | Section 8 |
| 2221931642   | Raiyan Ahmed     | Section 8 |
| 2131703642   | Touhid Ferdous   | Section 9 |
| 2212133042   | Jarif Mohsin     | Section 9 |
| 2131066642   | Sumaya Akter     | Section 9 |


***
#Othiti Introduction and Intended audience 

# 1 Introduction

## 1.1 Purpose

This document discusses Software Requirements for “Othiti”, a hotel management system for the Bangladeshi hospitality industry. This is aimed at anyone in the industry who wants to easily manage guest reservations, check-ins and check-outs, room availability, and billings while showcasing their services. “Othiti” reduces wait times for guests to receive service, increases guest handling capacity, and increases staff efficiency. Unlike traditional systems, “Othiti” will also allow guests to check room availability, select dates, and make reservations directly through the site. Additionally, it can attract new guests by showcasing all its services, facilities, and amenities. 

This system is designed to make life easier for hotel staff and speed up the booking process for hotel guests. It plans to achieve this by digitizing and automating the process of room allocations, reservations, billings, and feedback collection from customers (to better the customer experience). “Othiti” exists to ease service in hotels worldwide by removing the day-to-day hassles and frictions in their systems so they can do what they do best: host guests.

## 1.2 Intended Audience

This Software Requirements Specification (SRS) is made to serve a wide range of individuals engaged in the development, design, and usage of a hotel management system specific to the hospitality sector. The key targeted groups are:

- **Hotel Administrators:** Manage hotel operations, and manage access of staff to utilize the system for reservations, billing, and guest management.
- **Business Analysts:** Responsible for understanding and defining the business requirements for managing a hotel.
- **Project Managers (PMs):** Oversee the development and implementation of the "Othiti" system.
- **Marketing Staff:** Utilize the advertising features to promote the hotel and increase its customer base.
- **Developers:** Build, code, integrate systems, and deliver features.
- **Guests:** Interact with the platform to utilize the reservation system and discover the services provided by the hotel.
- **Potential Investors:** Interested in understanding the project’s limitations, scalability, market potential, and long-term value to invest.

The goal of the SRS is to foster a comprehensive understanding among all parties involved in the development, design, and use of the "Othiti" hotel management system by customizing the data specific to the needs of each group.


## 1.3 Intended Use

The Othiti Hotel Management System (HMS) is designed to cater to the unique needs of various stakeholders involved in the hotel’s operations, development, and investment. The system's purpose is to streamline hotel management processes, ensuring efficient and effective control over daily activities while offering guests a seamless and user-friendly experience.

### User Groups and Their Functions

#### 1.3.1 Hotel Administrators
Hotel Administrators are responsible for overseeing the smooth functioning of all hotel operations. The HMS will provide them with tools to:
- **Manage staff access**: Control permissions and access rights for front desk, housekeeping, and other personnel based on their roles.
- **Oversee reservations and bookings**: Track room availability in real time, manage bookings from multiple channels (direct, online, third-party agencies), and avoid overbooking issues.
- **Monitor guest management**: Access guest profiles, preferences, and stay history to ensure personalized service.
- **Billing and invoicing**: Review, approve, and handle guest billing and payments, ensuring accurate financial transactions and reporting.

**Key Functions for Administrators**: Access control, room inventory management, real-time data analytics, and guest satisfaction management.

#### 1.3.2 Business Analysts
Business Analysts use the HMS to understand the hotel's operational requirements and define business goals for improving service efficiency and profitability. The system will support them by providing:
- **Detailed reports and data analytics**: Access to operational data like occupancy rates, revenue streams, and guest feedback, which are essential for decision-making.
- **Monitoring trends**: Analyse guest behaviour patterns, peak booking periods, and financial data to optimise hotel operations and marketing strategies.
- **Identifying business opportunities**: Use data to recommend new services, pricing strategies, or operational improvements to increase profitability.

**Key Functions for Business Analysts**: Access to comprehensive reports, operational data analytics, and trend analysis tools.

#### 1.3.3 Project Managers (PMs)
Project Managers are responsible for ensuring that "Othiti" is developed, implemented, and maintained according to hotel requirements and timelines. They will use the system to:
- **Oversee the development process**: Track progress, ensure alignment with business objectives, and communicate with developers and stakeholders.
- **Monitor system performance**: Ensure the system runs smoothly during deployment, managing bug reports, feature requests, and system updates.
- **Coordinate with stakeholders**: Keep administrators, business analysts, and developers informed of project milestones, deadlines, and system enhancements.

**Key Functions for Project Managers**: Progress tracking, task management, system performance monitoring, and stakeholder communication.

#### 1.3.4 Marketing Staff
Marketing staff will leverage "Othiti" to boost the hotel’s visibility and attract more guests. They will use features like:
- **Advertising tools**: Promote special offers, discounts, and services across digital channels.
- **Customer engagement features**: Use guest data to create targeted marketing campaigns, loyalty programs, and personalised promotions.
- **Revenue tracking**: Analyse the success of marketing campaigns by linking them to bookings, occupancy rates, and revenue increases.

**Key Functions for Marketing Staff**: Customer data analysis, campaign management, loyalty programs, and targeted promotions.

#### 1.3.5 Developers
Developers are responsible for building, maintaining, and improving "Othiti" to meet the hotel's evolving requirements. Their usage of the system includes:
- **Building new features**: Implement functionalities like reservation systems, billing modules, and integration with third-party APIs (e.g., payment gateways, travel platforms).
- **System integration**: Ensure smooth communication between different system components such as the front desk, housekeeping, and guest management.
- **Testing and troubleshooting**: Monitor and resolve any technical issues, ensuring system stability and security.

**Key Functions for Developers**: Feature development, system integration, bug fixing, and performance optimization.

#### 1.3.6 Guests
Guests will interact with "Othiti" primarily through a web or mobile interface, allowing them to:
- **Make reservations**: Easily book rooms based on availability, view pricing, and manage their bookings.
- **Explore hotel services**: View and book additional services like spa appointments, restaurant reservations, or special events.
- **Self-check-in/check-out**: Reduce wait times by allowing guests to check-in and check-out digitally.
- **Access bills and payments**: View and settle bills using various payment methods, track previous stays, and review service charges.

**Key Functions for Guests**: Room reservations, service booking, billing access, and self-check-in/check-out.

#### 1.3.7 Potential Investors
Potential Investors will use "Othiti" to assess the hotel’s scalability, operational efficiency, and long-term growth potential. They will focus on:
- **System performance and scalability**: Reviewing how well the HMS supports current hotel operations and if it can scale with increased demand.
- **Operational insights**: Access financial reports, guest satisfaction metrics, and occupancy data to determine profitability and return on investment.
- **Market opportunities**: Identify potential markets for expansion or improvements to the HMS that could increase the hotel’s market competitiveness.

**Key Functions for Investors**: System scalability evaluation, financial and operational data review, and market potential analysis.

## 1.4 Product Scope

### 1.4.1 Overview
The "Othiti" hotel management system is a robust, integrated platform designed specifically for the hospitality industry. It aims to streamline hotel operations, enhance guest experiences, and improve business performance through a comprehensive suite of features tailored to the needs of various stakeholders, including hotel administrators, marketing staff, developers, and guests.

### 1.4.2 Benefits
- **Operational Efficiency**: Automates and streamlines various hotel processes, reducing manual work and errors, thereby improving staff productivity.
- **Enhanced Guest Experience**: Personalization features and a user-friendly interface increase guest satisfaction and loyalty, driving repeat business.
- **Data-Driven Decision Making**: Robust reporting tools enable data analysis that supports strategic planning and operational improvements.
- **Scalability**: The system is designed to grow with the hotel’s needs, allowing for easy integration of new features and services as the business expands.

### 1.4.3 Objectives
- **Increase Revenue**: Utilise marketing features to attract new guests and retain existing ones through effective loyalty programs and promotions.
- **Optimise Operations**: Streamline hotel management processes to reduce costs and improve service delivery.
- **Improve Customer Satisfaction**: Enhance the guest experience through personalized services and efficient handling of requests and complaints.
- **Support Business Growth**: Provide a scalable solution that adapts to the evolving needs of the hotel and supports future expansion.

### 1.4.4
#### Short-Term Goals (1-2 Years)
- Successfully launch the "Othiti" system in selected hotel locations and gather user feedback.
- Achieve a 20% reduction in operational costs through automation and efficiency improvements.

#### Long-Term Goals (3-5 Years)
- Expand the system's capabilities with advanced features such as AI-driven analytics and third-party integrations.
- Establish "Othiti" as a leading hotel management system in the market, achieving a 30% market share within the hospitality sector.


---

## 1.5 Risk Definitions

The Software Requirement Specification of this Hotel Management System highlights potential risks that may impact user experience, security, and system efficiency. Identifying and mitigating these risks ensures the smooth functioning of the system.

### 1.5.1 User Inactivity
Risk that hotel guests or staff may not actively engage with the system, leading to outdated booking information or missed notifications, potentially reducing system efficiency and user satisfaction.

### 1.5.2 System Downtime
Risk that the system may experience downtime due to technical issues, resulting in loss of booking opportunities, hindered check-ins/check-outs, and overall user frustration.

### 1.5.3 Data Security Breach
Risk of unauthorized access or data breaches, which could compromise sensitive user information, including payment details and personal data, threatening the system's integrity and user trust.

### 1.5.4 Inaccurate Data Entry
Risk that users (guests or staff) may enter incorrect information (e.g., booking dates, personal details), leading to errors in reservations, billing, or feedback, affecting the overall service quality.

### 1.5.5 Changing User Requirements
Risk that evolving guest preferences or hotel service updates might not be promptly integrated into the system, potentially causing misalignment between user needs and system functionality.

### 1.5.6 Network Issues
Risk that unreliable internet connectivity may disrupt access to the system, affecting booking processes, check-in/check-out procedures, and user feedback submission, leading to operational delays.

---

# 2 Overall Description

## 2.1 User Classes and Characteristics

The Hotel Management System is designed to cater to two primary user classes: Admin and Guest, each with distinct roles and access to specific functionalities.

### 2.1.1 User Class: Administrators
**Characteristics**:
- Has complete access to the system's features and functionalities, including managing room availability, amenities, and event details.
- Can monitor and manage guest reservations, billing, refunds, and feedback to ensure smooth operations.
- Responsible for maintaining the integrity and security of the platform, including handling user data and resolving technical issues.
- Utilizes the admin dashboard to oversee system activities, track reservations, and update room/event details.

### 2.1.2 User Class: Guests
**Characteristics**:
- Can register, log in, and access a personalized guest dashboard for managing their stay.
- Able to make reservations, compare available rooms, and view details about amenities and events offered by the hotel.
- Can provide feedback on their experience and request refunds if needed.
- Has access to billing details, a bill calculator, and payment options to complete transactions related to their stay.

## 2.2 User Needs

### 2.2.1 **Guest Preferences**
   - **Personalization:** Tailoring services based on past stays, preferences for room type, amenities, and dining options.
   - **Communication:** Offering easy ways for guests to communicate their needs or preferences before and during their stay.

### 2.2.2 **Booking Experience**
   - **User-Friendly Interface:** A seamless online booking process with clear information on rates, availability, and policies.
   - **Mobile Accessibility:** Ensuring that the booking platform is mobile-friendly, allowing users to make reservations on the go.

### 2.2.3 **Check-In and Check-Out Processes**
   - **Efficiency:** Streamlined check-in/check-out procedures to minimize wait times, including mobile check-in options.
   - **Flexibility:** Offering options for early check-in or late check-out when possible.

### 2.2.4 **Amenities and Services**
   - **Diverse Options:** Providing a variety of amenities (spa, gym, pool, dining) to cater to different guest needs.
   - **Accessibility:** Ensuring that facilities are accessible for all guests, including those with disabilities.

### 2.2.5 **Customer Support**
   - **24/7 Availability:** Offering round-the-clock support for any guest inquiries or issues.
   - **Multilingual Staff:** Having staff who can communicate in multiple languages to accommodate international guests.

### 2.2.6 **Feedback Mechanism**
   - **Surveys and Reviews:** Implementing tools for guests to share their feedback easily, both during and after their stay.
   - **Responsive Management:** Actively addressing concerns and using feedback to improve services.

### 2.2.7 **Safety and Security**
   - **Health Protocols:** Ensuring cleanliness and safety measures are in place, especially post-pandemic.
   - **Secure Environment:** Providing a safe environment with measures like keycard access and surveillance.

### 2.2.8 **Loyalty Programs**
   - **Rewards:** Creating loyalty programs that offer tangible benefits, encouraging repeat visits.
   - **Exclusive Offers:** Providing special deals or perks for returning guests.

### 2.2.9 **Sustainability Practices**
   - **Eco-Friendly Options:** Implementing sustainable practices that appeal to environmentally conscious travelers.
   - **Local Partnerships:** Collaborating with local businesses for eco-friendly products and services.

### 2.2.10 **Technology Integration**
   - **Smart Room Features:** Offering tech-savvy rooms with smart controls for lighting, temperature, and entertainment.
   - **Mobile Apps:** Providing an app for guests to manage bookings, request services, and access information about the hotel.

By focusing on these areas, hotel managers can better meet the diverse needs of their guests, enhance satisfaction, and foster loyalty.

## 2.3 Operating Environment of Hotel Management

The operating environment of hotel management encompasses various factors that influence how hotels function and provide services. Here are some key elements:

### 2.3.1 Economic Factors
- **Market Demand:** Fluctuations in tourism and business travel affect occupancy rates.
- **Pricing Strategies:** Competitive pricing based on demand and local events.

### 2.3.2 Technological Advances
- **Reservation Systems:** Online booking platforms and property management systems.
- **Guest Experience Tech:** Mobile check-ins, smart room technologies, and chatbots for customer service.

### 2.3.3 Regulatory Environment
- **Health and Safety Regulations:** Compliance with local laws regarding hygiene and safety.
- **Licensing and Permits:** Obtaining necessary permits for operation and services.

### 2.3.4 Competitive Landscape
- **Local Competitors:** Other hotels, hostels, and alternative accommodations like Airbnb.
- **Branding and Reputation:** Importance of online reviews and brand loyalty.

### 2.3.5 Social and Cultural Trends
- **Guest Preferences:** Increasing demand for personalized experiences and sustainable practices.
- **Cultural Sensitivity:** Understanding diverse customer backgrounds and needs.

### 2.3.6 Human Resources
- **Staffing:** Recruiting, training, and retaining skilled staff in a competitive labor market.
- **Employee Engagement:** Creating a positive work environment to enhance service quality.

### 2.3.7 Sustainability Practices
- **Eco-Friendly Initiatives:** Implementing green practices to reduce environmental impact.
- **Community Engagement:** Supporting local communities and sourcing products locally.
+
### 2.3.8 Global Factors
- **Travel Restrictions:** Impact of global events (e.g., pandemics) on travel and tourism.
- **Cultural Exchange:** Opportunities for international guests to experience local culture.

### 2.3.9 Marketing and Promotion
- **Digital Marketing:** Utilizing social media and online advertising to reach potential guests.
- **Loyalty Programs:** Encouraging repeat business through rewards and discounts.

Understanding and adapting to these factors is crucial for effective hotel management, ensuring both operational efficiency and guest satisfaction.

## 2.4 Constraints

Planning a scalable solution for the hotel, so it will be able to perform all tasks when the guest number is larger than expected. Also, we need to choose a perfect database and platform to ensure smooth performance. It is not possible to work on the website while it is in production, nor is it feasible to take it down from production at any time. Therefore, we need to complete the website on time. We must carefully manage our funds, as they are limited, ensuring proper allocation for development, hosting, and marketing. Furthermore, developers need access to all necessary hardware and software support to work effectively on the project.


## 2.5 Assumptions

We assume that both administrators and guests will be actively engaged with the platform, performing tasks such as managing bookings, checking room availability, and handling transactions. It is expected that guests will have a basic understanding of how to navigate the system for tasks like making reservations and managing their stay, and that administrators will possess the necessary skills and authority to manage the system efficiently. We also assume that the Software Requirements Specification (SRS) has been designed to meet the specific needs of all stakeholders involved in the project, including developers, testers, administrators, and guests. Finally, we assume that all users will have reliable internet connectivity and access to a browser on their devices for the smooth operation of the system.

# 3 Requirements
## 3.1 Functional Requirements

### 3.1.1 Registration 

As a new user (either a guest or hotel staff), I want to be able to register on the Hotel Management System so that I can create a secure account and gain access to relevant features and services, whether it be for making reservations, managing operations, or accessing hotel services.

## Functional Requirements

### 1. Account Creation (Guests and Staff)
- The system must provide a registration form where new users can input their required information:
  - **For guests**: Name, email, phone number, address, password, and optional preferences (e.g., preferred room type).
  - **For staff**: Name, role (e.g., front desk, housekeeping), employee ID, email, phone number, and password.
- Upon submission, the system must validate the information to ensure the required fields are filled in correctly.
- After validation, the system will create a unique user account with a unique User ID stored in the database.
- An email with a confirmation link must be sent to the user’s registered email address to verify the account.

### 2. Email Verification
- After registration, the system must send a verification email to the user’s provided email address.
- The user must click on the verification link to confirm the registration. The account should remain inactive until the email is verified.
- A confirmation message must appear once the user successfully verifies their account.

### 3. Password Requirements
- The system must enforce strong password rules during registration:
  - At least 8 characters long.
  - Contain both uppercase and lowercase letters, numbers, and at least one special character.
- The system should provide password strength feedback to users as they enter their password (e.g., weak, strong).

### 4. Staff Registration Approval Process
- Hotel administrators must be able to approve or reject new staff registration requests. Once a staff member completes the registration process, their account must remain in a pending status until approved.
- Administrators should receive a notification when a new staff member registers.

### 5. Error Handling
- The system should provide error messages for incorrect or missing information during registration (e.g., "email is invalid" or "password is too weak").
- If the user tries to register with an already existing email, the system must notify the user that the email is already in use.

### 6. Account Activation and Notifications
- Once the registration is successful and verified:
  - The user should be able to log in immediately with their credentials (for guests).
  - For staff, their account will remain pending until an administrator activates it.
- Both guests and staff should receive a welcome email after their account is activated, with instructions on how to access their dashboard and available features.


### 3.1.2 Login

As a user (whether hotel staff, administrator, or guest), I want to securely log in to the Hotel Management System so that I can access my specific dashboard, view information, and perform my assigned tasks based on my role.

## Functional Requirements

### 1. User Authentication
- The system must provide a secure login page where users enter their username and password.
- The system should authenticate users by checking the credentials against the stored user data in the database.
- Users should be given the option to reset their password in case they forget it by providing a registered email address or phone number.

### 2. Role-Based Access Control (RBAC)
- Upon successful login, users must be directed to their role-specific dashboard (e.g., administrators, front desk staff, guests, housekeeping, etc.).
- The system must restrict access to specific features and data based on the user’s role. For example:
  - Hotel Administrators can access all modules (reservations, billing, reports, etc.).
  - Guests can only access their reservation and billing details.
  - Housekeeping can only view room statuses and updates.

### 3. Session Management
- The system must maintain a user’s session for a set duration (e.g., 30 minutes) after login, ensuring that they remain logged in without re-authenticating during that time unless manually logged out.
- The system must automatically log out users after a period of inactivity (configurable).

### 4. Multi-Factor Authentication (Optional for High-Security Systems)
- To increase security, the system should support multi-factor authentication (MFA) where users are required to enter a one-time password (OTP) sent to their registered phone or email in addition to their username and password.

### 5. Login Attempt Restrictions
- The system must lock the account after five failed login attempts within a set period (e.g., 15 minutes) and prompt the user to either wait for a specific time or reset their password.
- An admin must be notified if there are repeated failed login attempts on sensitive accounts (e.g., administrators or managers).

### 6. Forgot Password Functionality
- The user must be able to recover their account via an email-based password recovery process or a security question, ensuring the ability to reset their password without contacting support.

### 7. Logout Option
- Users must be able to log out manually from any page via a visible logout button.
- Upon logout, the system should terminate the user session and redirect them to the login page.


### 3.1.3 Room Reservation

**As a guest**, I want to be able to search for available rooms, select a suitable room, and make a reservation so I can book my stay at the hotel.

**Success Criteria:**
- The guest can search for rooms based on availability, room type, and price range.
- Once a room is selected, the guest can provide booking details (check-in date, check-out date, number of guests) and submit the reservation.
- The system will confirm the reservation and display the booking summary with a confirmation number.
- The guest will receive a confirmation email with reservation details.

**Failure Criteria:**
- If the room is not available for the selected dates, the system will display a message indicating that no rooms are available.
- If the booking details are incomplete, the system will prompt the guest to fill in the missing information before proceeding.

### 3.1.4 Room Comparison

**As a guest**, I want to compare different rooms based on features, prices, and availability so I can choose the best option for my stay.

**Success Criteria:**
- The guest can select multiple rooms and view a side-by-side comparison of their features (e.g., room size, amenities, price).
- The system will display the availability and pricing of each selected room for the chosen dates.
- The guest can directly proceed to book a room from the comparison page.

**Failure Criteria:**
- If no rooms are selected for comparison, the system will prompt the guest to choose rooms.
- If rooms have different availability dates, the system will notify the guest of conflicts in room availability.



## 3.1.5 Manage Room Availability and Reservations

**As a** hotel manager,  
**I want** to easily manage room availability and reservations,  
**so that** I can optimize room occupancy and provide excellent service to my guests.

### Acceptance Criteria:
1. **View Room Availability:**
   - The system must display a calendar view of room availability.
   - Users can filter by date, room type, and occupancy.

2. **Create New Reservations:**
   - Users can input guest details, check-in and check-out dates, and room preferences.
   - The system checks availability in real-time before confirming the reservation.

3. **Modify Existing Reservations:**
   - Users can update guest information, change check-in/check-out dates, or modify room types.
   - The system must ensure that any changes still comply with availability.

4. **Cancel Reservations:**
   - Users can easily cancel a reservation, and the room will be marked as available again.
   - Cancellation policies (e.g., deadlines for free cancellation) are clearly communicated to the user.

5. **Notifications:**
   - Users receive email or SMS notifications upon booking confirmation, modifications, and cancellations.
   - Guests should also be notified of any changes to their reservations.

6. **Reporting:**
   - The system should generate reports on occupancy rates, booking trends, and cancellations for management review.

7. **User Roles:**
   - Different roles (e.g., admin, front desk staff) have appropriate access levels to manage reservations.

### User Interaction Flow:
1. The manager logs into the reservation system.
2. The manager navigates to the availability calendar to check current room status.
3. Upon identifying an available room, the manager initiates the reservation process by entering guest information.
4. The system validates the inputs and confirms the reservation, sending a notification to the guest.
5. If a reservation needs modification, the manager accesses the existing reservation and makes the necessary changes.
6. For cancellations, the manager selects the reservation and follows the prompts to cancel, ensuring the room becomes available again.

### Conclusion:
This user story outlines the essential features and interactions needed to effectively manage room availability and reservations. It emphasizes usability for the hotel staff while ensuring a smooth experience for guests.

### 3.1.6 Event Management :

## User Story Overview
As a Hotel Event Coordinator, I want to manage events efficiently within the hotel management system, so that I can ensure seamless planning, execution, and tracking of various events hosted at the hotel.

## Functional Requirements

### 1. Event Creation and Management
- The system must allow the event coordinator to create new events, including fields for:
  - Event name
  - Date
  - Time
  - Duration
  - Type
  - Expected number of attendees
  - Special requirements (e.g., catering, audiovisual)
- The coordinator should be able to edit and delete existing events.

### 2. Venue Management
- The system should enable the coordinator to select available venues within the hotel for each event.
- It must check the venue's availability based on the event date and time.

### 3. Resource Allocation
- The system must allow the coordinator to allocate resources (e.g., staff, equipment) to each event.
- It should provide an overview of resource availability and potential conflicts.

### 4. Budget Management
- The system must include a budgeting tool to help the coordinator estimate costs related to each event, including venue rental, catering, and additional services.

### 5. Notifications and Reminders
- The system should send automated notifications and reminders to relevant staff about upcoming events, changes, or additional requirements.

### 6. Reporting and Analytics
- The system must generate reports on past events, including attendance, revenue, and customer feedback, to inform future planning.

### 7. Customer Interface
- The system should provide a customer-facing interface for clients to request events, view available venues, and see preliminary pricing.


### 3.1.7 User Dashboard

As a Guest, I want to access a personalized dashboard, so that I can view and manage my reservations, billing information, and other relevant details about my stay.

#### Success:
- Upon login, the Guest is directed to the User Dashboard, displaying current reservation details (room type, check-in/check-out dates, and booking status).
- The dashboard provides options to update personal information, view billing history, and check available amenities.
- Users can access a summary of past reservations and provide feedback for completed stays.
- If the user has no active reservations, the dashboard displays relevant options for making a new reservation.

#### Failure:
- If the system encounters an error, a message is displayed to the user indicating, "Unable to retrieve dashboard information. Please try again later."
- In case of unauthorized access attempts, the user is redirected to the login page.

---

### 3.1.8 Amenities Management

As an Admin, I want to manage hotel amenities, so that guests can access up-to-date information about available amenities during their stay.

#### Success:
- Admin can add, edit, or remove amenities through the admin dashboard, ensuring guests have access to accurate information.
- The system displays all available amenities, including descriptions, images, and availability status, in the user dashboard.
- Changes made by the Admin are immediately reflected on the guest-facing side, ensuring real-time updates.

#### Failure:
- If an error occurs during the updating of amenities, the system displays a notification: "Error updating amenities. Please try again."
- Unauthorized attempts to access the amenities management feature result in the user being redirected to the login page.

---

### 3.1.9 User Feedback

As a Guest, I want to provide feedback on my stay, so that I can share my experience and help the hotel improve its services.

#### Success:
- Guests can access a feedback form through the User Dashboard, allowing them to rate different aspects of their stay (room cleanliness, staff service, amenities) using a star-rating system.
- Guests can submit additional comments or suggestions through a text box.
- Feedback submitted by guests is stored in the system and accessible by the Admin for review and service improvement.
- The system confirms successful submission of feedback with a message: "Thank you for your feedback."

#### Failure:
- If there is an issue submitting feedback, a message displays: "Unable to submit feedback. Please try again later."
- Attempts to submit feedback without a valid reservation prompt an alert: "Feedback can only be submitted for completed stays."

## 3.1.10 Billing Function

**User Story:**
As a hotel manager, I want my concierges to easily calculate the bills of a guest during reservations & checkouts to provide quick service and reduce wait times. Also be able to refund reservations, if a guest cancels.

### Success Criteria:
- The system generates accurate bills with room charges, services, and taxes.
- The system updates the bill at checkout and provides a final invoice.
- Refunds for canceled reservations are processed according to hotel policy.
- All transactions and refunds are logged for record-keeping.

### Failure Criteria:
- Errors in bill calculation prevent finalization of the invoice until resolved by the concierge.
- Failed refunds trigger alerts and display error messages.
- Missing charges prompt the manager or concierge to manually update the bill.

## 3.1.11 Admin Dashboard

**As a hotel manager,**  
I want to see all available rooms, guest reservations, make refunds, check-in times, check-out times, and all payments done,  
**so that** I can efficiently manage guest stays, process payments, and handle refunds.

---

### Success Criteria:

### 1. Comprehensive Room and Reservation Overview:
- The admin dashboard displays:
  - All available and occupied rooms with real-time status updates.
  - Current and future guest reservations, with check-in and check-out details.
  - Occupancy rates and room availability trends to help with planning.

### 2. Real-time Check-in/Check-out Information:
- The system updates guest check-in and check-out statuses in real-time, allowing the manager to track the current occupancy.
- Notifications are triggered for upcoming check-ins or check-outs, helping the manager monitor guest activity.

### 3. Payment and Refund Processing:
- The dashboard provides a detailed overview of all payments made, including:
  - Payment statuses (completed, pending, or failed).
  - Methods of payment (e.g., credit card, cash).
- Refunds can be initiated directly from the dashboard, with an audit trail showing:
  - Successful, pending, or failed refunds.
  - Real-time updates on refund processing.

### 4. Alerts and Notifications:
- Notifications are automatically sent for:
  - Payment failures or overdue balances that require attention.
  - Refund processing errors or success confirmations.
  - Any system errors affecting room availability or guest reservation data.

---

### Failure Criteria:

### 1. Incorrect Room Availability or Reservation Data:
- If room availability or reservation data is incorrect or outdated, the system should:
  - Display a clear error message.
  - Prompt the manager to refresh or contact IT support for resolution.

### 2. Payment or Refund Errors:
- If there are issues with payment or refund processing (e.g., incorrect amounts, failed transactions), the system should:
  - Trigger an error notification with the specific issue.
  - Provide guidance on manual verification or reprocessing the payment or refund.

### 3. Delayed Real-time Updates:
- If guest check-in/check-out times or payment statuses are not updated in real time, the system should:
  - Notify the manager immediately, recommending manual verification or troubleshooting.

### 4. System Failure for Refund Processing:
- If refund requests fail or do not reflect correctly, the system should:
  - Send an error alert to the manager with details on the issue.
  - Advise reattempting the refund or contacting IT support for assistance.

## 3.2 Non-Functional Requirements

### 3.2.1 Performance Requirements

1. **Speed**: The hotel management system should respond to actions (like making a booking or checking availability) within 2-3 seconds to ensure smooth operation.
2. **Handling Busy Times**: The system should be able to handle more users during busy periods (like holidays or special events) without slowing down or crashing.

### 3.2.2 Security Requirements

1. **Protecting Data**: The system must keep all customer information (like names, addresses, and payment details) safe from hackers and unauthorized access.
2. **Access Control**: Only authorized staff should be able to access sensitive information or make important changes in the system.
3. **Record Keeping**: The system should keep a log of all important activities (like bookings, payments, and cancellations) for at least 6 months to help track any issues.

### 3.2.3 Usability Requirements

1. **Easy to Use**: The system should be simple and intuitive so that hotel staff can quickly learn to use it without extensive training.
2. **Mobile Access**: The system should work well on tablets and smartphones, allowing hotel staff to manage bookings and check-ins on the go.

### 3.2.4 Reliability Requirements

1. **Backup and Recovery**: The system should automatically back up important data regularly and be able to recover within an hour if there’s a problem.
2. **System Availability**: The system should be reliable and work at least 99.95% of the time, minimizing any downtime.

### 3.2.5 Legal and Compliance Requirements

1. **Data Privacy**: The system must follow data privacy laws like GDPR, ensuring that customers can request their data be updated or deleted when needed.
2. **Payment Security**: All payments processed through the system must comply with security standards to protect customers' financial information.

### 3.2.6 Maintainability Requirements

1. **Easy to Update**: The system should be designed in a way that makes it easy to update or improve individual parts (like the booking feature) without affecting the whole system.
2. **Error Reporting**: The system should be able to detect problems and alert staff, allowing quick fixes to prevent major issues.
***
