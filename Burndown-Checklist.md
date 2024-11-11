
## Completed (Completely tested and working)
- Create tasks based on user input.
- Prioritize tasks according to user-defined criteria.
- Secure user authentication and authorization.
- Offer tasks lists, filter, and search functionality.
- Encrypt and store passwords securely.
- Store the users' actions after logging in.

| Requirement | Test Case Description                                      | Test Type            | Test Source   |
|-------------|-------------------------------------------------------------|----------------------|---------------|
| FR 1.1      | Create tasks with valid input                               | Unit testing         | TestCase01    |
| FR 1.3      | Prioritize tasks                                            | Unit testing         | TestCase03    |
| FR 1.4      | Authenticate user with correct credentials                  | Unit testing         | TestCase07    |
| FR 1.10     | Ensure password encryption is applied during storage        | Unit testing         | TestCase08    |
| FR 1.12     | Log user actions after successful authentication            | Unit testing         | TestCase10    |
| FR 1.7      | Test filtering and searching functionality for tasks        | Automated UI testing | TestCase12    |

## Completed (Has tests but needs more tests or fixes)
- Assign tasks to specific users or teams.
- Allow team members to collaborate on tasks by sharing updates and comments.
- Set deadlines for tasks based on user input.
- Enable the users to reset their passwords.

| Requirement | Test Case Description                                      | Test Type    | Test Source   |
|-------------|-------------------------------------------------------------|--------------|---------------|
| FR 1.2      | Assign tasks to users and teams                             | Unit testing | TestCase02    |
| FR 3.1      | Set deadlines for tasks                                     | Unit testing | TestCase05    |
| FR 1.9      | Test task collaboration by adding comments and updates      | Unit testing | TestCase13    |
| FR 1.11     | Validate password reset workflow                            | Unit testing | TestCase09    |

## Completed (Untestable)
- Provide a clean and intuitive user interface for easy navigation and task management.
- Display tasks and their deadlines in a calendar view to aid in scheduling and planning.

## Completed (Untested)
- Store and retrieve task data securely.
- Track the progress of tasks throughout their lifecycle.
- Synchronize task data across platforms in real-time to ensure consistency.

## Uncompleted
- Store the sessions information and its timestamp for user authentication.
