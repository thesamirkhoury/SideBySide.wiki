# Requirements

The System is a webapp that should implement the following requirments:

## Functional Requirements

- Notification support.
- Chat support.
- Ability to attach files to forms and tickets.
- Ability to open tickets and send chats.
- Admins have the ability to approve new users.

## Non Functional Requirements

- The website must use the Brand Colors.
- The website must use the Brand Specific font.
- The website must use the sub-brand “Mizam HaHammah”’s logo.

# UML Diagram

![UML](https://user-images.githubusercontent.com/96683609/157502141-cf5d1afd-1d83-4dbc-aabe-6fbf9d2a08dc.png)

# Use case templates

## - User Use cases

### Open a ticket

- **Brief Description:**
A user opens a ticket to the admins.

- **Actors:**
A registered and approved user, and a database.

- **Pre-conditions:**
That the user is logged in.

- **Basic Flow:**
S1. The User clicks on the “open a new ticket” option, in his personal area.
S2. The User Types the Subject of the Ticket.
S3. The User Types the body of the Ticket.
S4. The User Clicks on "submit a ticket" button.
S5. The system records the ticket in the database, and delegates it to the appropriate department.

- **Alternate Flows:**
  None.
- **Exception Flows:**
  @S2: User did not supply a subject, Display Message.
  @S3: User did not provide a body, Display Message.
  @S5: database error, ticket not stored in the database, display message.
- **Post Conditions:**
  A new ticket is created, and will be recorded in the database.
  <hr/>

### Register for lectures

- **Brief Description:**
A user signs up for lectures.

- **Actors:**
A registered and approved user, and a database.

- **Pre-conditions:**
That the user is logged in.

- **Basic Flow:**
S1. The user clicks on the “register for lectures” option.
S2. The System displays the available lectures.
S3. The user then chooses lecture he want.
S4. The System checks if there are available seats.
S5. The System creates a new registered guest in the database.
S6. The System sends a confirmation email to the user with the date and time.

- **Alternate Flows:**
  None.
- **Exception Flows:**
  @S4: No available seats in chosen lecture, Display message.
  @S5: database error, ticket not stored in the database, display message.
  @S6: The user’s email is not available on record, Ask for input from the user.

- **Post Conditions:**
  A user will be register, and will be recorded in the database, and an email notification is sent to the user.
  <hr/>

### Fill a form

- **Brief Description:**
A user fills a form in order to send documents, or request a specific help.
- **Actors:**
A registered and approved user, and a database.
- **Pre-conditions:**
That the user is logged in.
- **Basic Flow:**
S1. The user clicks on the “fill a form” option.
S2. The system displays opened forms to be filled.
S3. The user chooses a form he wants to fill.
S4. The system displays the form's fields and file upload to be filled.
S5. The user fills the form and uploads all necessary files.
S6. The user clicks on the submit button.
S7. The system records the filled form.
S8. The System sends a confirmation email to the user with the date and time.

- **Alternate Flows:**
  None.
- **Exception Flows:**
  @S2: No available forms, Display message.
  @S3: Unsupported file uploaded, Display message.
  @S7: database error, ticket not stored in the database, display message.
  @S8: The user’s email is not available on record, Ask for input from the user.
- **Post Conditions:**
A new form will be filled out, and will be recorded in the database.
  <hr/>

# System Architecture

## Architecture Diagram
<img width="1061" alt="Architecture Diagram" src="https://user-images.githubusercontent.com/96683609/158548209-6143da27-c615-45b2-ab26-e2aaa3d575d8.png">

## System Details

- Website is to be built on react framework.
- Website is to use Google’s firebase database for both Authentications & database.
- The website will be hosted on Google’s firebase hosting.
- The “chat with an agent” feature will use Amazon’s intercom plugin or any other similar plugin .

## Website structure

1. **Admin panel:**
    - Reply to open tickets.
    - Close tickets.
    - View & manage forms.
    - Manage user & approve new users.
    - Create new post & manage current posts.
    - Manage coupons & discounts.
    - Manage lectures & registered list.

2. **Visitor personal data:**
    - Fill a form.
    - Open tickets.
    - View coupons & discounts.
    - Edit personal details.
    - Sign up for meetings.
    - Check new information.

3. **Blog page:**
    - View blog posts (NO LOGIN REQUIRED)
