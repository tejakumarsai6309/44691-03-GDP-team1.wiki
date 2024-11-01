
## Project Overview
This Task Management Application is developed using Spring Boot, Thymeleaf, and MySQL to manage task creation, assignment, prioritization, and user authentication. It emphasizes secure data handling, user role-based access, and task management features.

## Tools and Services Used
- **Eclipse IDE**: For development and project management.
- **Spring Boot**: Framework for application setup, security, and dependency management.
- **Thymeleaf**: Template engine for building dynamic HTML pages.
- **MySQL**: Relational database for storing user and task information.
- **JUnit**: For unit testing of application components.
- **Mockito**: For mocking dependencies in tests.
- **MySQL Workbench**: For managing and validating the database.
- **Spring Security Test**: For authentication and authorization testing.

## Setting Up the Development Environment

### Prerequisites
- **Java Development Kit (JDK)** 11 or higher.
- **Eclipse IDE** with Spring Tools Suite (STS) plugin for enhanced Spring Boot support.
- **MySQL** (community version or above) with MySQL Workbench for database setup.
- **Maven** (already included with Spring Boot) for dependency management.

### Steps to Set Up the Environment
1. **Clone the Project Repository**
   ```bash
   git clone <repository-url>
### Open in Eclipse
1. Launch Eclipse and select `File > Import > Maven > Existing Maven Projects`.
2. Browse to the project directory and import it.

### Configure the MySQL Database
1. Open `application.properties` in the `src/main/resources` directory.
2. Modify the following properties to use your local database credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/task_management_db
   spring.datasource.username=yourUsername
   spring.datasource.password=yourPassword
   spring.jpa.hibernate.ddl-auto=update
- **Ensure the Database**: Make sure the `task_management_db` is created in MySQL Workbench.

4. **Install Dependencies**
   - Use Maven to install dependencies:
     ```bash
     mvn clean install
     ```

5. **Run the Application**
   - Start the Spring Boot application by running the main method in `TaskManagementApplication.java` or by using:
     ```bash
     mvn spring-boot:run
     ```
   - Access the application at [http://localhost:8080](http://localhost:8080).
## Running Code for Testing

1. **Running Unit Tests**
   - **JUnit** is used for unit testing.
   - Run tests by navigating to `src/test/java` and running test files individually or as a suite.
   - Tests cover controllers, services, and repositories to verify individual components.

2. **Running Integration Tests**
   - Integration tests ensure proper functionality across application layers.
   - Use the `@SpringBootTest` annotation on integration test classes.
   - Run integration tests from `src/test/java` in Eclipse or by executing:
     ```bash
     mvn test
     ```
3. **Mock Testing with Mockito**
   - **Mockito** is used for simulating dependencies in unit tests.
   - Tests using Mockito can be found under `src/test/java`, where services and repositories are tested with mock dependencies.

4. **Database Validation in MySQL Workbench**
   - After testing, use **MySQL Workbench** to validate data stored in tables like `users`, `tasks`, and `roles`.

5. **Authentication Testing**
   - **Spring Security Test** is configured for testing secure endpoints.
   - Run authentication and authorization tests using the provided Spring Security test utilities.
## Modifying for Personal Accounts
To allow another developer to use their own credentials, update the database configuration in `application.properties`:

- Change `spring.datasource.username` and `spring.datasource.password` to match their local MySQL credentials.
- If using other cloud-based services, update the API keys or endpoint URLs in `application.properties` without exposing sensitive data.
## Testing Plan Overview
This test plan ensures the application's core features work as expected, focusing on task management, user authentication, and data security.

1. **Task Management Testing**
   - **Creation, Assignment, and Prioritization**: Tests to validate creating, assigning, and prioritizing tasks.
   - **Test Cases**:
     - Valid inputs: Typical text input, priority levels.
     - Invalid inputs: Empty fields, invalid characters.
     - Edge cases: Maximum character limit, boundary dates.
   - **Pass/Fail Criteria**: Task management functions should work without errors.

2. **User Authentication and Authorization Testing**
   - **Login, Encryption, and Reset**: Tests for logging in, password encryption, and password reset processes.
   - **Test Cases**:
     - Successful logins: Valid credentials.
     - Failed logins: Invalid or missing credentials.
     - Edge cases: Passwords with special characters.
   - **Pass/Fail Criteria**: Successful login with valid credentials, secure password storage.
3. **User Interface Testing**
   - **UI Layout, Navigation, and Role-Specific Views**: Verifies that users see appropriate UI elements based on roles.
   - **Test Cases**:
     - General: UI renders correctly for different roles.
     - Error cases: Missing data fields.
   - **Pass/Fail Criteria**: UI elements function as intended for each role.

4. **Data Security and Synchronization Testing**
   - **Encryption and Synchronization**: Ensures data encryption and real-time updates.
   - **Test Cases**:
     - General: Verify encrypted data storage.
     - Error cases: Simulate network issues.
   - **Pass/Fail Criteria**: Data remains encrypted, and real-time sync works across platforms.
