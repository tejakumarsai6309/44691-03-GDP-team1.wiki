
# Iteration Plan - Group 1 GDP

## Uncompleted Tasks from Previous Iteration
| Task | Reason for Incompletion |
|------|-------------------------|
| Create basic HTML template using Thymeleaf for a clean and intuitive user interface | Team member not present due to medical emergency |

## Tasks from the Previous Iteration Plan Moved to the Current Plan
- Create basic HTML template using Thymeleaf for a clean and intuitive user interface
- User Secure authorization is moved to the current iteration.


## Task Assignments

| Student | Task | Verification |
|---------|------|--------------|
| Hari Chaithanya Kotapati | Create basic HTML template using Thymeleaf for a clean and intuitive user interface. User Security by adding authorization to each user type. | Use Thymeleaf tags for dynamic HTML rendering and integrate Spring Security to restrict access by user roles, ensuring only authorized users can view or interact with specific content. |
| Teja Kumar Muppala | Creating access for the admin to assign tasks to specific users or teams. Create a task assignment form for admins in Thymeleaf and secure the functionality with Spring Security to ensure only admins can access it. | Create a task assignment form for admins in Thymeleaf and secure the functionality with Spring Security to ensure only admins can access it. |
| Vaishnavi Inturi | Encrypt and store the passwords securely using Bcrypt password encoder. | Use `BcryptPasswordEncoder` in Spring Security to hash passwords before storing them in the database. This ensures secure password storage by making the hashed passwords difficult to reverse-engineer. |
| Laxminaryana Pakanati | Enable the users to reset their passwords. Provide easy navigation and task management. | Provide a password reset form in Thymeleaf, with clear instructions, and handle the reset via a token sent to the user's email. Ensure the UI is easy to navigate and manage tasks. |


## Concrete Plan
- We will check each task by reviewing the code, testing the app, and making sure everything works as expected.
- Team members will show their finished tasks at the next meeting.
- We'll also confirm the functionality of each task during the meeting.
