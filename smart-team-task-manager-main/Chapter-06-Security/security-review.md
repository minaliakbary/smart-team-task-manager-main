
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
