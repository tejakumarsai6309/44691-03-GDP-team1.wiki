# Test Plan for Task Master

## 1. Introduction
This document outlines the test plan for the task management application, developed using Spring Boot, Thymeleaf, and MySQL. The goals of this plan are to ensure that the application meets the specified functional requirements, including task creation, assignment, prioritization, user authentication, and data security.

Constraints for this plan include limited time for non-functional testing, such as performance testing, and a focus on core functionality over extended features like advanced reporting.

## 2. References
- **TaskMaster app** for managing tasks, whether you're working alone or with a team. It's easy to use and has lots of cool features. You can make lists for your tasks, organize them how you like, and even share them with your team. It works on computers and phones, so you can use it anywhere. Plus, it reminds you of deadlines, helps you figure out what to do first, and tracks your progress. You can also customize it to fit your way of working, and it works with other apps too. Basically, TaskMaster makes it easy to get stuff done!
- **Link to Functional Requirements**: [Functional Requirements - Iteration 2](https://github.com/tejakumarsai6309/44691-03-GDP-team1/wiki/Functional-Requirements-Iteration-2)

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

### 3. User Interface and Navigation
- Provide a clean and intuitive user interface.
- Offer task lists, filtering, and search functionality.
- Allow team members to collaborate on tasks by sharing updates and comments.

### 4. Data Security and Synchronization
- Store and retrieve task data securely.
- Synchronize task data across platforms in real-time.
- Store session information and timestamps for authentication.

| **Feature Description**               | **List of Functional Requirements** |
|---------------------------------------|-------------------------------------|
| **Task Management**                   | FR 1.1 (Create tasks), FR 1.2 (Assign tasks), FR 1.3 (Prioritize tasks), FR 3.3 (Display tasks in a calendar), FR 4.1 (Set deadlines), FR 4.2 (Track progress) |
| **User Authentication and Authorization** | FR 2.1 (User authentication), FR 2.2 (Encrypt passwords), FR 2.3 (Password reset), FR 4.4 (Store user actions) |
| **User Interface and Navigation**     | FR 3.1 (Provide UI), FR 3.2 (Task lists, filtering, searching), FR 3.4 (Collaborate on tasks) |
| **Data Security and Synchronization** | FR 2.4 (Store and retrieve data securely), FR 4.5 (Synchronize task data), FR 4.6 (Store session information) |

## 4. Features Not to be Tested
1. **Cross-Platform Compatibility Testing**
   - **Reason**: May not be required if the application is initially intended for a single platform.

2. **Integration with External Systems**
   - **Reason**: If there are no third-party integrations, these tests may not be necessary.

3. **Performance Testing for Large Scale Users**
   - **Reason**: If the application is in the early stages and not expected to have many concurrent users, performance testing may not be critical.

## 5. Approach

### Tools
- **JUnit** for unit testing 
- **Mockito** for mock testing 
- **MySQL Workbench** for database validation
- **Spring Security Test** for authentication and authorization testing.

### Methods
- **Unit Testing**: JUnit will be used to test individual components like controllers, services, and repositories.
- **Integration Testing**: Verifying interactions between application layers, particularly between service and database.
- **UI Testing**: Using Junit to validate user interactions like task creation, assignment, and UI navigation.
- **Security Testing**: Ensuring proper encryption of passwords and secure user authentication with Spring Security Test.

## 6. Test Deliverables

The deliverables for the testing phase will cover each functional requirement with specific testing methods, cases, and criteria to ensure thorough validation of the system's features. The testing will be grouped into categories based on the functional areas being tested. Below is a detailed breakdown for each category:

### 1. Task Management Testing
- **How it will be tested**:
   - Create tasks: Test the ability to create tasks with various inputs, ensuring that tasks can be saved correctly when all required fields are filled in with valid data, as well as testing scenarios where fields are left empty or contain invalid characters.
   - Assign tasks: Validate that tasks can be assigned to users and teams correctly, testing both manual assignments and automatic rules-based assignments.
   - Prioritize tasks: Verify that users can set priorities on tasks (e.g., high, medium, low) and that tasks can be reordered based on priority settings.
   - Deadlines: Test the ability to set deadlines for tasks, modify them, and remove deadlines as necessary. Ensure the system handles these actions correctly without data loss or corruption.

- **Test Cases**:
   - General cases: Include creating tasks with typical text input, setting deadlines, assigning priorities, and assigning tasks to users.
   - Error cases: Handle invalid scenarios such as empty fields, prohibited special characters, or invalid dates.
   - Edge cases: Test boundary conditions like creating tasks with the maximum number of characters allowed in the description field or creating tasks with future and past dates.

- **Pass/Fail Criteria**:
   - All unit tests should pass for valid scenarios and produce appropriate error handling for invalid cases.
   - Task management features should behave consistently across different test conditions.

### 2. User Authentication and Authorization Testing
- **How it will be tested**:
   - Login/Logout functionality: Validate that users can log in and out using their credentials, and that authentication tokens or sessions are handled correctly.
   - Password encryption: Test that passwords are stored securely using encryption methods like hashing (e.g., Bcrypt).
   - Password reset: Verify that the password reset process works as expected, including sending a password reset email and allowing the user to update their password.

- **Test Cases**:
   - General cases: Test successful login attempts with valid credentials, as well as logging out.
   - Error cases: Try logging in with incorrect or missing passwords and verify that error messages are displayed.
   - Edge cases: Test passwords with minimum and maximum lengths, as well as passwords containing special characters.

- **Pass/Fail Criteria**:
   - Authentication should succeed with correct credentials and reject invalid ones, providing relevant error messages for failed attempts.
   - Passwords should be stored in an encrypted format, not in plain text.

### 3. User Interface Testing
- **How it will be tested**:
   - Navigation and usability: Ensure that the user interface (UI) is intuitive, with elements properly arranged for easy navigation and task management.
   - Role-specific views: Validate that different user roles (e.g., admin, standard user) see the appropriate UI elements based on their permissions.

- **Test Cases**:
   - General cases: Check that the UI renders correctly for users with different roles and that elements (buttons, menus) function as intended.
   - Error cases: Test the behavior of the UI when required data fields are missing or incorrect.
   - Edge cases: Display a large number of tasks in the list to ensure the interface handles it without lagging or crashing.

- **Pass/Fail Criteria**:
   - The interface should load without errors and allow users to interact smoothly.
   - All expected UI elements should be visible and functional for the given user role.

### 4. Data Security and Synchronization Testing
- **How it will be tested**:
   - Data encryption: Ensure that data such as passwords and sensitive information are encrypted before being stored in the database.
   - Real-time synchronization: Test that data changes (e.g., task updates) synchronize across platforms and devices in real-time.

- **Test Cases**:
   - General cases: Verify that data is encrypted before storage and can be decrypted securely when accessed.
   - Error cases: Simulate synchronization failures due to network disruptions and ensure the system can recover once the network is restored.

- **Pass/Fail Criteria**:
   - Data should always be stored in an encrypted state, and real-time synchronization must function properly across different platforms.

## Task Management

| **Requirement** | **Test Case Description**                   | **Test Type** | **Person Responsible**    | **Completed**          | **Test Case Sheet**          |
|-----------------|---------------------------------------------|---------------|---------------------------|------------------------|------------------------|
| FR 1.1          | Create tasks with valid input               | Unit          | Laxmi Naryana Pakanati     | November 10, 2024      |[Test Case01](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase01.xlsx) |
| FR 1.2          | Assign tasks to users and teams             | Integration   | Teja Kumar                 | November 15, 2024      |[Test Case02](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase02.xlsx) |
| FR 1.3          | Prioritize tasks                            | Unit          | Hari Chaithanya            | November 18, 2024      |[Test Case03](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase03.xlsx) |
| FR 3.3          | Display tasks and deadlines in a calendar view | UI          | Vaishnavi Inturi           | November 22, 2024      |[Test Case04](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase04.xlsx) |
| FR 4.1          | Set deadlines                               | Unit          | Laxmi Naryana Pakanati     | November 1, 2024       |[Test Case05](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase05.xlsx) |
| FR 4.2          | Track progress through task status updates  | Unit          | Teja Kumar                 | November 25, 2024      |[Test Case06](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase06.xlsx) |

## User Authentication and Authorization

| **Requirement** | **Test Case Description**                   | **Test Type** | **Person Responsible**    | **Completed**          |**Test Case Sheet**          |
|-----------------|---------------------------------------------|---------------|---------------------------|------------------------|------------------------|
| FR 2.1          | Authenticate user with correct credentials  | Unit          | Laxmi Naryana Pakanati     | October 30, 2024       |[Test Case07](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase07.xlsx) |
| FR 2.2          | Ensure password encryption is applied       | Unit          | Vaishnavi Inturi           | November 5, 2024       |[Test Case08](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase08.xlsx) |
| FR 2.3          | Validate password reset workflow            | Integration   | Teja Kumar                 | November 7, 2024       |[Test Case09](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase09.xlsx) |
| FR 4.4          | Log user actions after successful authentication | Integration | Laxmi Naryana Pakanati     | November 12, 2024      |[Test Case10](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase10.xlsx) |

## User Interface and Navigation

| **Requirement** | **Test Case Description**                   | **Test Type** | **Person Responsible**    | **Completed**          |**Test Case Sheet**          |
|-----------------|---------------------------------------------|---------------|---------------------------|------------------------|------------------------|
| FR 3.1          | Verify main UI elements render correctly    | UI            | Hari Chaithanya            | October 28, 2024       |[Test Case11](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase11.xlsx) |
| FR 3.2          | Test filtering and searching functionality  | UI            | Vaishnavi Inturi           | November 3, 2024       |[Test Case12](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase12.xlsx) |
| FR 3.4          | Test task collaboration by adding comments  | Integration   | Teja Kumar                 | November 6, 2024       |[Test Case13](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase13.xlsx) |

## Data Security and Synchronization

| **Requirement** | **Test Case Description**                   | **Test Type** | **Person Responsible**    | **Completed**          |**Test Case Sheet**          |
|-----------------|---------------------------------------------|---------------|---------------------------|------------------------|------------------------|
| FR 2.4          | Test data encryption and secure storage     | Unit          | Laxmi Naryana Pakanati     | November 1, 2024       |[Test Case14](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase14.xlsx) |
| FR 4.5          | Verify real-time data synchronization       | Integration   | Hari Chaithanya            | November 4, 2024       |[Test Case15](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase15.xlsx) |
| FR 4.6          | Validate session storage and timestamps     | Unit          | Teja Kumar                 | November 8, 2024       |[Test Case16](https://github.com/tejakumarsai6309/44691-03-GDP-team1/blob/main/Test%20Cases/TestCase16.xlsx) |
