# Client Meeting Minutes II

## 1. Who was present?
- Harichaithanya Kotapati (S567067)
- Teja Kumar Muppala (S565960)
- LaxmiNarayana Yadav Pakanati (S564223)
- Vaishnavi Inturi (S567121)
- Dr. Mark Chai (Client)

## 2. Meeting Agenda
- Overview of technologies and methodologies to be implemented in the research.
- Discussion on implementation of basic task creation form.
- Development and implementation of login page for users and admins.
- Creating entities or models in Java to create tables in the database.
- Forms rendered correctly when accessed via the Spring Boot application.
- Providing access for the admin to assign specific tasks to users.

## 3. Specific Questions Asked (and Who Asked Them)
- **Harichaithanya Kotapati:** Asked to show the implementation of the task creation form in the browser.
- **Teja Kumar Muppala:** Are the dummy users created with proper access based on their roles?
- **Laxminarayana Yadav Pakanati:** Show the implementation of the entities or tables for the user, role, and task.
- **Vaishnavi Inturi:** Visualize the login pages and process of user logging into the application.

## 4. Specific Answers Given
- **Will the form be dynamic and easy to use?**
  - Yes, the form will be responsive and user-friendly. We'll use frontend technologies like Thymeleaf or a similar templating engine with Spring Boot to ensure the form dynamically updates and provides a seamless user experience.

- **Will there be separate login pages for users and admins?**
  - No, there will be a single login page, but access rights will vary depending on the user’s role. Admins will be directed to a dashboard where they can manage tasks, while users will have access to their personal task list.

- **How are you creating the database structure using Java models?**
  - We will use JPA (Java Persistence API) to define entities, where each entity represents a table in the database. For example, a Task entity will map to a tasks table in the database, and fields like taskName, description, and dueDate will represent columns.

- **How will the admin assign tasks to users?**
  - Admins will have a special dashboard where they can view all users and assign tasks to them. The tasks will be linked to users in the backend using JPA, and the admin can track the status of these tasks via their own interface.

## 5. Action Items: What We Will Show in the Next Meeting
- We’ll show how tasks and their deadlines are clearly displayed, allowing users to manage tasks and admins to oversee all tasks in the system.
- We’ll demonstrate how role-based access control is implemented, allowing admins to manage tasks and users to view their own tasks, all secured through Spring Security.
- We’ll present an easy-to-use navigation system, where admins can assign tasks and users can view and update their tasks seamlessly.
- We’ll demonstrate a smooth, responsive interface designed for easy navigation on both desktop and mobile devices.
- We’ll show how user passwords are securely encrypted using Bcrypt during registration and stored safely in the database.

## 6. When is the Next Meeting
- The next client meeting is scheduled for 09/16/24
