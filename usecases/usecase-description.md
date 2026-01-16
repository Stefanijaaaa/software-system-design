## View team details
ID 1  
The MIBIS allows unregistered users to view a list of teams.  

---

## Manage tasks
ID 2  
Users can create, update, track, and manage tasks, including assigning tasks to themselves or others.  

---

## Send report
ID 3  
Users can generate and export reports of their task progress, which can be shared with managers.  

---

## Create Template
| **ID**               | 4                                                                                                                                                                                                        |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Description**      | System users (employees, managers) can create templates from scratch and then use these templates to create new tasks.                                                                                  |
| **Primary Actors**   | User                                                                                                                                                                                           |
| **Secondary Actors** | None                                                                                                                                                                                                     |
| **Preconditions**    | The user must be logged in.                                                                                                                                                                              |
| **Main Flow**        | 1. The use case begins when the user clicks on "Create new template."<br>2. The user fills in the required and optional data.<br>3. The user saves the template.<br>4. The system saves the template. |
| **Alternative Flow** | None                                                                                                                                                                                                     |
| **Post-conditions**  | The new template is saved in the system.  

---

## Create task from template
ID 5  
System users (employees, managers) will be able to create templates from scratch. The users can then create new tasks from stored templates.  

---

## Filter tasks
ID 6  
Users can apply filters to view tasks that meet certain criteria, such as task status, deadlines, or priority.  

---

## Find tasks exceeding budget
ID 10  
The system automatically detects unfinished tasks that have exceeded the budget and sends notifications to the relevant users.  

---

## Log in/out
ID 11  
Allows users to log in or log out of the system.  

---

## Setup Notifications
| **ID** | 9 |
|---|---|
| **Description** | User can configure different task-related notifications using the task view.<br>Simple notifications, such as status and description changes can be enabled using the corresponding checkbox.<br>More complex notifications, such as the excess of the task budget and upcoming deadlines, can be configured in a more fine-grained way. |
| **Primary Actors** | User  |
| **Secondary Actors** | None |
| **Preconditions**  | User has to be logged in.<br>User has to have permissions to edit task notifications. |
| **Main Flow**  | 1. Use case starts when User opens the task view.<br>2. IF User clicks the "Send Status Change Notifications" checkbox.<br>2.1 System displays "Status Change Notifications Set." textbox.<br>2.2 System displays the checkmark in the checkbox.<br>3. IF User clicks the "Send Description Change Notifications" checkbox.<br>3.1 System displays "Description Change Notifications Set." textbox.<br>3.2 System displays the checkmark in the checkbox.<br>4. IF User selects the "Send Task Budget Excess Notification At" slider and sets a particular percentage value.<br>4.1 System displays "Budget Excess Notifications Set. You will receive a notification when the budget has exceeded *selected value*." textbox.<br>4.2 System saves and displays the value on the slider.<br>EXTENTION POINT(Set Budget Excess Notification)<br>5. IF User selects the "Send Deadline Notifications" dropdown and sets a particular date value.<br>5.2 System displays "Deadline Notifications Set. You will receive a notification on *selected value*." textbox.<br>5.3 System displays the selected date next to the dropdown.<br>EXTENTION POINT(Set Deadline Notification)<br>6. System stores selected notification-related values in the database.<br>7. System creates a pub/sub link between the User and the Task for notifications that were setup. |
| **Alternative Flow** | User logs out.<br>User closes the app. DB Write Failure. |
| **Post-conditions** | A notification is setup in the system. |

---

## Set up upcoming deadline notifications
ID 13  
Users can set up notifications to alert them that a deadline is nearing for a certain task.  

---

## Manage time estimate
ID 15  
Allows manager to review time estimates and act accordingly.  

---

## Manage users
| **ID** | 16 |
|---|---|
| **Description** | Managers can create, edit, assign employees to teams, delete employee accounts, and change user roles. |
| **Primary Actors** | Manager |
| **Secondary Actors** | None |
| **Preconditions**  | User has to be logged in.<br>User has to have an account created by the manager. |
| **Main Flow**  | 1. The use case begins when the Manager selects the "Manage Users" option from the menu.<br>2. The Manager selects the "Create New User" option or "Existing User Option."<br>3. If the Manager creates a new user:<br>3.1 Manager enters user details and creates a new user.<br>4. The Manager assigns the user to the specified team.<br>5. The Manager views the list of users and selects an existing user to edit.<br>6. The Manager updates the user's information and submits changes. |
| **Alternative Flow** | None  |
| **Post-conditions** | An existing user must be able to work on a task.<br>The new user's details are saved to the system.  |

---

## Assign tasks
ID 17  
Allows managers to assign tasks to certain users.  

---

## Work with reports
ID 18  
Allows managers to work with reports.  

---

## Get employees' work time
ID 19  
Allows accountant role to view working hours of employees.  

---

## Send salary payment
ID 20  
Allows accountant role to send payment to employee's bank.  

---

## Log payment
ID 21  
The system logs the payment to the history of payments.  

