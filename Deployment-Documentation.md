# TaskMaster Deployment Documentation

This document details the steps required to deploy the **TaskMaster** Spring Boot project, using Eclipse as the development environment and MySQL as the database.

---

## Prerequisites

1. **Eclipse IDE**: Install the latest version of Eclipse IDE for Java Developers.
2. **Java Development Kit (JDK)**: Install JDK 8 or higher and configure environment variables (`JAVA_HOME` and `PATH`).
3. **MySQL Database**: Install MySQL Server and configure it for local or cloud-based deployment.

---

## Step 1: Setting Up the Backend Environment in Eclipse

1. **Clone the Project Repository**
   - Open Eclipse, navigate to **File > Import > Git > Projects from Git**.
   - Enter the repository URL for the TaskMaster project and clone it into Eclipse.

2. **Configure Project in Eclipse**
   - Import the project as a Maven project (**File > Import > Existing Maven Projects**).
   - Ensure dependencies are resolved by running **Maven > Update Project**.

3. **Configure Database in `application.properties`**
   - Open `src/main/resources/application.properties`.
   - Add the following MySQL database configuration (update `DB_NAME`, `DB_USER`, and `DB_PASSWORD` accordingly):

     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/taskmaster_db
     spring.datasource.username=DB_USER
     spring.datasource.password=DB_PASSWORD
     spring.jpa.hibernate.ddl-auto=update
     spring.jpa.show-sql=true
     ```

4. **Install Dependencies**
   - Ensure all dependencies, including Spring Boot, Spring Security, and MySQL JDBC Driver, are listed in `pom.xml`.
   - Run **Maven > Update Project** to download the necessary dependencies.

---

## Step 2: MySQL Database Configuration

1. **Create MySQL Database**
   - Log in to MySQL and create a new database for TaskMaster:

     ```sql
     CREATE DATABASE taskmaster_db;
     ```

2. **Update Database Connection Settings**
   - Ensure the `application.properties` file contains the correct database name, username, and password.

---

## Step 3: Configuring Build and Deployment Settings

1. **Update `application.properties` for Deployment**
   - Set the database and server configurations for production. For example:

     ```properties
     server.port=8080
     spring.datasource.url=jdbc:mysql://<production-database-url>:3306/taskmaster_db
     spring.jpa.hibernate.ddl-auto=validate
     ```

2. **Configure `pom.xml` for Packaging**
   - Ensure the `pom.xml` file includes the necessary plugins to build the project as a JAR or WAR file, depending on the deployment server.
   - For Spring Boot applications, add:

     ```xml
     <packaging>jar</packaging>
     ```

3. **Generate JAR File**
   - Run `mvn clean install` or `mvn package` in Eclipse to create the executable JAR file, located in the target folder.

---

## Step 4: Deploying to Production Server

1. **Choose a Cloud Hosting Platform**
   - Select a platform (e.g., Render, AWS) that supports Java Spring Boot deployments.

2. **Deploy to Render**
   - Create an account at Render and link your GitHub repository containing TaskMaster.
   - Follow the Render documentation to set up a new Web Service for your backend.
   - Configure Render environment variables for database settings:
     - `DB_NAME`
     - `DB_USER`
     - `DB_PASSWORD`
   - Set build and start commands:
     - **Build command**: `./mvnw clean install`
     - **Start command**: `java -jar target/taskmaster.jar`

3. **Configure Security Settings**
   - Set up any additional security (e.g., SSL) and environment variables specific to the production environment on the Render dashboard.

4. **Monitor Deployment**
   - Use Render’s logs to monitor the deployment process and ensure the server is running without issues.

---

## Step 5: Testing the Deployment

1. **Verify Backend Functionality**
   - Test endpoints and database interactions to ensure all core functionalities are working as expected.

2. **Database Connection Check**
   - Verify that the application connects to the production MySQL database and performs CRUD operations.

3. **Testing User Authentication and Authorization**
   - Confirm that only authenticated and authorized users can access and perform task operations.

4. **UI Testing**
   - Test the web UI to ensure all components, including the task list, calendar view, and search filters, are displayed correctly.

---

## Step 6: Publishing and Maintenance

1. **Monitor Application**
   - Set up logging (e.g., using Logback or Log4J) and monitoring tools to keep track of application performance and logs.

2. **Regular Updates**
   - Periodically update dependencies and security patches for the application and server.

3. **Backups**
   - Configure regular database backups to prevent data loss.

4. **Rollback Plan**
   - Keep previous stable versions of the project in case a rollback is needed.

---


