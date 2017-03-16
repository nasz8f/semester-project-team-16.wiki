### Title
Login and Logout from a user account.

### Description
The user will type in their username and password credentials in order to properly login to their account on the system.  The user will then be able to click a Logout Button to log out of the system.

### Triggers
The user opens the website and clicks to begin typing their login credentials.

### Actors
User

### Preconditions
To login the user must already be registered with a valid username and password in the system.  To logout the user must already be logged in.

### Main Success Scenario
The user has successfully logged in and is notified with a message that says so, followed by being directed to the respective homepage(Student or Admin). Then Once the user has clicked the logout button they will successfully be logged out with a message saying such. They are then redirected to the Login page.

### Alternate Success Scenarios
The user is informed that their username and/or password is not valid.

### Failed End Condition
The user is not notified that their username and/or password was not valid as the website elects to just do nothing instead, leaving the user confused.

### Extensions
Submit, Register

### Steps of Execution
1. The Use Case starts when the user opens the website and clicks the text box to insert their username.
2. The User enters their Username followed by their Password.
3. The User clicks the Login button.
4. If successful, the User is informed that they have successfully logged in.  They are then directed to their respective homepage(Student or Admin).
5. If failed, The user is informed that their username and/or password was invalid and the text boxes for username and password are cleared.
6. The Register button will direct the user to the register page to create a username and password.
7. The logout button will log the user out of the system and direct them to the Login page.

### Use Case Diagram
![](/Users/Nick/Desktop/Login Use Case.jpg)
