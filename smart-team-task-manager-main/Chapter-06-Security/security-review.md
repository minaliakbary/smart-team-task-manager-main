
# Chapter 6 - Security Review

## Project
Smart Team Task Manager

## 1. User Roles and Permissions

The system has three user roles:

### Admin
- Has full access to the system.
- Can view, create, edit and delete all tasks.
- Can manage users.
- Can assign roles to users.
- Can view all reports.

### Manager
- Can view all tasks.
- Can create and edit tasks.
- Can delete tasks.
- Can monitor team activities.
- Cannot manage users or change user roles.

### Member
- Can view tasks assigned to them.
- Can create new tasks.
- Can edit their own tasks.
- Cannot delete other users' tasks.
- Cannot manage users or change permissions.

## 2. Permission Summary

| Permission | Admin | Manager | Member |
|---|---|---|---|
| View all tasks | Yes | Yes | No |
| Create tasks | Yes | Yes | Yes |
| Edit all tasks | Yes | Yes | No |
| Edit own tasks | Yes | Yes | Yes |
| Delete tasks | Yes | Yes | No |
| Manage users | Yes | No | No |
| Assign roles | Yes | No | No |
| View reports | Yes | Yes | No |


## 3. Sensitive Endpoints

The following API endpoints require security protection:

| Endpoint | Method | Required Role | Security Purpose |
|---|---|---|---|
| /api/auth/login | POST | Public | User authentication |
| /api/users | GET | Admin | View user information |
| /api/users/:id | PUT | Admin | Update user information |
| /api/users/:id/role | PUT | Admin | Change user roles |
| /api/tasks | GET | Authenticated Users | Access tasks |
| /api/tasks | POST | Admin, Manager, Member | Create a task |
| /api/tasks/:id | PUT | Admin, Manager, Task Owner | Update a task |
| /api/tasks/:id | DELETE | Admin, Manager | Delete a task |

### Security Rules

- Users must log in before accessing protected endpoints.
- Only Admin can manage users and assign roles.
- Members can only update their own tasks.
- Unauthorized requests must be rejected.


## 4. Security Risks and Solutions

| Security Risk | Possible Impact | Proposed Solution |
|---|---|---|
| Unauthorized Access | Users may access tasks or information they are not allowed to see. | Use Authentication and Authorization to verify users and control their permissions. |
| SQL Injection | Attackers may manipulate database queries through user input. | Use Parameterized Queries and validate user input. |
| Weak Password Security | User accounts may be compromised if passwords are not stored securely. | Use Password Hashing to protect stored passwords. |
| Brute-Force Login Attacks | Attackers may repeatedly try passwords to access user accounts. | Apply Rate Limiting to login requests. |
| Sensitive Data Exposure | Private information or application secrets may be exposed. | Use HTTPS in production, store secrets in Environment Variables, and return controlled error messages. |

## 5. Conclusion

Security is an important part of the Smart Team Task Manager.
The system should verify user identities, control access permissions, validate input, and protect sensitive information.
