### Data Management Plan for Task Management

### Users Table:
| Field    | Data Type           | Description                           |
|----------|---------------------|---------------------------------------|
| User ID  | INTEGER (Primary Key) | Unique identifier for each user.    |
| Username | VARCHAR(50)         | User's chosen username.               |
| Email    | VARCHAR(100)        | User's email address.                 |
| Password | VARCHAR(255) (encrypted) | Encrypted password for user authentication. |
| Role     | VARCHAR(100) | Role of the user (team leader or team member). |

### Tasks Table:
| Field        | Data Type          | Description                               |
|--------------|--------------------|-------------------------------------------|
| Task ID      | INTEGER (Primary Key) | Unique identifier for each task.       |
| Description  | TEXT               | Description of the task.                  |
| Priority     | VARCHAR(100)  | Priority level of the task.('Low', 'Medium', 'High')     |
| Deadline     | DATETIME           | Deadline for completing the task.         |
| Status       | VARCHAR(100)  | Current status of the task. ('Pending', 'In Progress', 'Completed')|
| Assigned To  | INTEGER (Foreign Key to Users) | User ID of the user to whom the task is assigned. |

### Task Assignments Table:
| Field          | Data Type           | Description                                 |
|----------------|---------------------|---------------------------------------------|
| Assignment ID  | INTEGER (Primary Key) | Unique identifier for each task assignment. |
| Task ID        | INTEGER (Foreign Key to Tasks) | Task ID of the assigned task.         |
| User ID        | INTEGER (Foreign Key to Users) | User ID of the user assigned to the task. |

### Sessions Table:
| Field       | Data Type           | Description                             |
|-------------|---------------------|-----------------------------------------|
| Session ID  | INTEGER (Primary Key) | Unique identifier for each session.  |
| User ID     | INTEGER (Foreign Key to Users) | User ID of the user associated with the session. |
| Timestamp   | DATETIME            | Timestamp indicating when the session occurred. |

### Logs Table:
| Field     | Data Type           | Description                                       |
|-----------|---------------------|---------------------------------------------------|
| ID    | INTEGER (Primary Key) | Unique identifier for each log entry.         |
| User ID   | INTEGER (Foreign Key to Users) | User ID of the user associated with the log entry. |
| Action    | TEXT                | Description of the action performed (e.g., task creation, assignment). |
| Timestamp | DATETIME            | Timestamp indicating when the action occurred.     |

