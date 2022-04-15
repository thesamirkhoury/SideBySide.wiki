
# 1. Registered User Use cases

## Open a ticket

- **Brief Description:**
A user opens a ticket to the admins.

- **Actors:**
A registered and approved user, and a database.

- **Pre-conditions:**
A logged in user.

- **Basic Flow:**
S1. The User clicks on the “open a new ticket” option, in his Personal Dashboard.
S2. The User Types the Subject of the Ticket.
S3. The User Types the body of the Ticket.
S4. The User Clicks on "submit a ticket" button.
S5. The system records the ticket in the database, and delegates it to the appropriate department.

- **Alternate Flows:**
  None.
- **Exception Flows:**
  @S2: User did not supply a subject, Display Message.
  @S3: User did not provide a body, Display Message.
  @S5: Database error, ticket not stored in the database, display message.
- **Post Conditions:**
  A new ticket is created, and will be recorded in the database.

## Register for lectures

- **Brief Description:**
A user signs up for lectures.

- **Actors:**
A registered and approved user, and a database.

- **Pre-conditions:**
A logged in user.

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
  @S5: Database error, ticket not stored in the database, display message.
  @S6: The user’s email is not available on record, Ask for input from the user.

- **Post Conditions:**
  A user will be register, and will be recorded in the database, and an email notification is sent to the user.


## Fill a form

- **Brief Description:**
A user fills a form in order to send documents, or request a specific help.
- **Actors:**
A registered and approved user, and a database.
- **Pre-conditions:**
A logged in User.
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
  @S7: Database error, ticket not stored in the database, display message.
  @S8: The user’s email is not available on record, Ask for input from the user.
- **Post Conditions:**
A new form will be filled out, and will be recorded in the database.
  
<hr/>

## View Coupons. 

* **Brief Description:**
A User views relevant coupons based on his city.

 * **Actors:**
A registered and approved user, and a database.

* **Pre-conditions:**
A logged in user.

* **Basic Flow:**
S1. The User clicks on the “View Coupons” option, in his Personal Dashboard.
S2. The System Displays all available relevant coupons.
S3. The User Selects a relevant coupon and clicks the redeem button.
S4. The System will display a coupon code popup.
S5. The System Will Record this action.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: No Available Coupons, Dispaly a message.
  @S4: Database error, display message.
* **Post Conditions:**
A User will redeem a coupon.
  <hr/>


# 2. Admin Use cases

## Manage Blog. 

* **Brief Description:**
An admin adds a new post to the blog, or Edits or Deletes an Existing Blog Post.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Blog Posts Tab.

* **Basic Flow:**
S1. Admin Clicks on New, Edit or Delete Button.
S2. The System Prompt the admin with an appropriate popup window.
S3. The System updates the database accordingly.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: Admin did not supply Required information in the popup window, display an error message.
  @S3: Database error, Post not stored in the database, display message.
* **Post Conditions:**
  A Post will be created, updated or deleted.
  <hr/>

## Manage Lectures. 

* **Brief Description:**
An admin adds a new Lecture, or Edits or Deletes an Existing Lecture.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Lectures Tab.

* **Basic Flow:**
S1. Admin Clicks on New, Edit or Delete Button.
S2. The System Prompt the admin with an appropriate popup window.
S3. The System updates the database accordingly.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: Admin did not supply Required information in the popup window, display an error message.
  @S3: Database error, Post not stored in the database, display message.
* **Post Conditions:**
A Lecture will be created, updated or deleted.
  <hr/>

## Manage Forms. 

* **Brief Description:**
An admin Creates a new Form, or manage existing Forms.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Forms Tab.

* **Basic Flow:**
S1. Admin Clicks on New, Edit, Delete or View Button.
S2. The System Prompt the admin with an appropriate popup window.
S3. The System updates the database accordingly.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: Admin did not supply Required information in the popup window, display an error message.
  @S3: Database error, Post not stored in the database, display message.
* **Post Conditions:**
A Form will be created, modified or viewed.
  <hr/>

## Manage Tickets. 

* **Brief Description:**
An admin Replies to an open ticket.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Tickets Tab.

* **Basic Flow:**
S1. Admin Clicks on Reply Button.
S2. a Reply Popup is shown.
S3. An admin writes his reply to the ticket and clicks send.
S4. The system Records the reply and sends it to the original sender.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S3: Admin did not provide a body, Display Message.
  @S4: Database error, ticket not stored in the database, display message. 
* **Post Conditions:**

  <hr/>



## Manage Coupons. 

* **Brief Description:**
An admin Publishes a new Coupon, or manage existing coupons.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Tickets Tab.

* **Basic Flow:**
S1. Admin Clicks on New, Edit or Delete Button.
S2. The System Prompt the admin with an appropriate popup window.
S3. The System updates the database accordingly.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: Admin did not supply Required information in the popup window, display an error message.
  @S3: Database error, Post not stored in the database, display message.
* **Post Conditions:**
A Coupon will be created, updated or deleted.
  <hr/>

## Approve New Users. 

* **Brief Description:**
An Admin Approving new users in the waiting list.

 * **Actors:**
An admin, and a database.

* **Pre-conditions:**
The Admin Should be logged in, and in the Manage Users Tab.

* **Basic Flow:**
S1. Admin Clicks on Approve button next to the user information.
S2. The system displays a confirmation popup.
S3. The System updates the database to allow the user to login.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S3: Database error, Post not stored in the database, display message.
* **Post Conditions:**
  A New User will be approved.
  <hr/>


# 3. Unregistered User Use cases

## View Blog Posts. 

* **Brief Description:**
A User can view a blog post.

 * **Actors:**
A user, and a database.

* **Pre-conditions:**
None.

* **Basic Flow:**
S1. The User chooses the blog option in the nav bar.
S2. The Website displays the blog posts.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: No Posts available, Display a message. 
* **Post Conditions:**
The user views the blog posts.
  <hr/>

## Login. 

* **Brief Description:**
A Registered User logs in to his personal Dashboard.

 * **Actors:**
An Approved user, and a database.

* **Pre-conditions:**
None.

* **Basic Flow:**
S1. The user clicks on the login button.
S2. The User enters his credentials.
S3. The System Logs him into the Dashboard.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S2: User is not approved, Display a message.
  @S2: Incorrect Credentials, Display a message.
* **Post Conditions:**
The User will be logged into the Dashboard.
  <hr/>


## Sign up. 

* **Brief Description:**
A User can Sign up to the waiting list.

 * **Actors:**
A user, and a database.

* **Pre-conditions:**
None.

* **Basic Flow:**
S1. The User clicks on the sign up button.
S2. The Website displays a form.
S3. The User fills the form.
S4. The Website records the user's information in the database, and Waits until an admin approves him.

* **Alternate Flows:**
  None.
* **Exception Flows:**
  @S3: User does not fill required fields, Display a message.
  @S4: Database error, Post not stored in the database, display message.
* **Post Conditions:**
  A new user will be added to the waiting list.
  <hr/>


