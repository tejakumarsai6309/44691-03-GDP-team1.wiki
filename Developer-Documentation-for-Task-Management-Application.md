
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
