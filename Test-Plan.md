# Test Plan for Task Master

## 1. Introduction
This document outlines the test plan for the task management application, developed using Spring Boot, Thymeleaf, and MySQL. The goals of this plan are to ensure that the application meets the specified functional requirements, including task creation, assignment, prioritization, user authentication, and data security.  
Constraints for this plan include limited time for non-functional testing, such as performance testing, and a focus on core functionality over extended features like advanced reporting.

## 2. References
- **TaskMaster app** for managing tasks, whether you're working alone or with a team. It's easy to use and has lots of cool features. You can make lists for your tasks, organize them how you like, and even share them with your team. It works on computers and phones, so you can use it anywhere. Plus, it reminds you of deadlines, helps you figure out what to do first, and tracks your progress. You can also customize it to fit your way of working, and it works with other apps too. Basically, TaskMaster makes it easy to get stuff done!
- **Link to Functional Requirements:** [https://github.com/tejakumarsai6309/44691-03-GDP-team1/wiki/Functional-Requirements-Iteration-2](https://github.com/tejakumarsai6309/44691-03-GDP-team1/wiki/Functional-Requirements-Iteration-2)

## 3. Features to be Tested
The functional requirements can be grouped into related features for testing:
### 1. Task Management
   - Create tasks based on user input.
   - Assign tasks to specific users or teams.
   - Prioritize tasks according to user-defined criteria.
   - Set deadlines for tasks.
   - Display tasks and their deadlines in a calendar view.
   - Track the progress of tasks throughout their lifecycle.

### 2. User Authentication and Authorization
   - Secure user authentication and authorization.
   - Encrypt and store passwords securely.
   - Enable password resets for users.
   - Store user actions after logging in.
   - Send email notifications for password resetting.

### 3. User Interface and Navigation
   - Provide a clean and intuitive user interface.
   - Offer task lists, filtering, and search functionality.
   - Allow team members to collaborate on tasks by sharing updates and comments.

### 4. Data Security and Synchronization
   - Store and retrieve task data securely.
   - Synchronize task data across platforms in real time.
   - Store session information and timestamps for authentication.

### 5. Notifications and Reminders
   - Send reminders to users about upcoming task deadlines.

### Feature Description Mapping
| Feature                        | List of Functional Requirements                                      |
|--------------------------------|-----------------------------------------------------------------------|
| Task Management                | FR 1.1 (Create tasks), FR 1.2 (Assign tasks), FR 1.3 (Prioritize tasks), FR 3.3 (Display tasks in a calendar), FR 4.1 (Set deadlines), FR 4.2 (Track progress) |
| User Authentication and Authorization | FR 2.1 (User authentication), FR 2.2 (Encrypt passwords), FR 2.3 (Password reset), FR 4.3 (Send email notifications), FR 4.4 (Store user actions) |
| User Interface and Navigation  | FR 3.1 (Provide UI), FR 3.2 (Task lists, filtering, searching), FR 3.4 (Collaborate on tasks) |
| Data Security and Synchronization | FR 2.4 (Store and retrieve data securely), FR 4.5 (Synchronize task data), FR 4.6 (Store session information) |
| Notifications and Reminders    | FR 4.7 (Send reminders) |

## 4. Features Not to be Tested
1. **Cross-Platform Compatibility Testing**
   - Reason: May not be required if the application is initially intended for a single platform.
2. **Integration with External Systems**
   - Reason: If there are no third-party integrations, these tests may not be necessary.
3. **Performance Testing for Large Scale Users**
   - Reason: If the application is in the early stages and not expected to have many concurrent users, performance testing may not be critical.

## 5. Approach
### Tools
- **JUnit** for unit testing
- **Mockito** for mock testing
- **MySQL Workbench** for database validation
- **Spring Security Test** for authentication and authorization testing

### Methods
- **Unit Testing:** JUnit will be used to test individual components like controllers, services, and repositories.
- **Integration Testing:** Verifying interactions between application layers, particularly between service and database.
- **UI Testing:** Using Junit to validate user interactions like task creation, assignment, and UI navigation.
- **Security Testing:** Ensuring proper encryption of passwords and secure user authentication with Spring Security Test.

## 6. Test Deliverables
The deliverables for the testing phase will cover each functional requirement with specific testing methods, cases, and criteria to ensure thorough validation of the system's features. The testing will be grouped into categories based on the functional areas being tested.

### 1. Task Management Testing
- **How it will be tested:**
   - Create tasks: Test the ability to create tasks with various inputs.
   - Assign tasks: Validate task assignments to users and teams.
   - Prioritize tasks: Verify users can set priorities.
   - Deadlines: Test setting, modifying, and removing deadlines.
- **Pass/Fail Criteria:**
   - All unit tests should pass for valid scenarios and produce appropriate error handling for invalid cases.

### 2. User Authentication and Authorization Testing
- **How it will be tested:**
   - Login/Logout functionality.
   - Password encryption.
   - Password reset.
- **Pass/Fail Criteria:**
   - Authentication should succeed with correct credentials.
   - Passwords should be stored in an encrypted format.

### 3. User Interface Testing
- **How it will be tested:**
   - Navigation and usability.
   - Role-specific views.
- **Pass/Fail Criteria:**
   - The interface should load without errors and allow users to interact smoothly.

### 4. Data Security and Synchronization Testing
- **How it will be tested:**
   - Data encryption.
   - Real-time synchronization.
- **Pass/Fail Criteria:**
   - Data should always be stored in an encrypted state.

### 5. Notifications and Reminders Testing
- **How it will be tested:**
   - Email reminders.
- **Pass/Fail Criteria:**
   - Notifications must be sent successfully when configured conditions are met.

## 7. Test Schedule
### Task Management
| Requirement | Test Case Description                       | Test Type    | Person Responsible         | Completed         |
|-------------|---------------------------------------------|--------------|----------------------------|-------------------|
| FR 1.1      | Create tasks with valid input               | Unit         | Laxmi Naryana Pakanati     | November 10, 2024  |
| FR 1.1      | Handle errors on invalid task input         | Unit         | Vaishnavi Inturi           | November 12, 2024  |
| FR 1.2      | Assign tasks to users and teams             | Integration  | Teja Kumar                 | November 15, 2024  |
| FR 1.3      | Prioritize tasks and verify ordering        | UI           | Hari Chaithanya            | November 18, 2024  |
| FR 3.3      | Display tasks and deadlines in a calendar   | UI           | Vaishnavi Inturi           | November 22, 2024  |
| FR 4.2      | Track progress through task status updates  | Unit         | Teja Kumar                 | November 25, 2024  |

### User Authentication and Authorization
| Requirement | Test Case Description                          | Test Type   | Person Responsible         | Completed         |
|-------------|------------------------------------------------|-------------|----------------------------|-------------------|
| FR 2.1      | Authenticate user with correct credentials     | Unit        | Laxmi Naryana Pakanati     | October 30, 2024   |
| FR 2.2      | Ensure password encryption is applied          | Unit        | Vaishnavi Inturi           | November 5, 2024   |
| FR 2.3      | Validate password reset workflow               | Integration | Teja Kumar                 | November 7, 2024   |
| FR 4.3      | Send email notifications for password resetting | Integration | Hari Chaithanya            | November 10, 2024  |
| FR 4.4      | Log user actions after successful authentication | Integration | Laxmi Naryana Pakanati     | November 12, 2024  |

### User Interface and Navigation
| Requirement | Test Case Description                          | Test Type   | Person Responsible         | Completed         |
|-------------|------------------------------------------------|-------------|----------------------------|-------------------|
| FR 3.1      | Verify main UI elements render correctly       | UI          | Hari Chaithanya            | October 28, 2024   |
| FR 3.2      | Test filtering and searching functionality     | UI          | Vaishnavi Inturi           | November 3, 2024   |
| FR 3.4      | Test task collaboration                        | Integration | Teja Kumar                 | November 6, 2024   |

### Data Security and Synchronization
| Requirement | Test Case Description                          | Test Type   | Person Responsible         | Completed         |
|-------------|------------------------------------------------|-------------|----------------------------|-------------------|
| FR 2.4      | Test data encryption and secure storage        | Unit        | Laxmi Naryana Pakanati     | November 14, 2024  |
| FR 4.5      | Validate real-time synchronization across devices | Integration | Vaishnavi Inturi           | November 17, 2024  |
| FR 4.6      | Test session information is stored correctly   | Unit        | Hari Chaithanya            | November 19, 2024  |

### Notifications and Reminders
| Requirement | Test Case Description                          | Test Type   | Person Responsible         | Completed         |
|-------------|------------------------------------------------|-------------|----------------------------|-------------------|
| FR 4.7      | Send reminders for upcoming task deadlines     | Unit        | Teja Kumar                 | November 20, 2024  |
