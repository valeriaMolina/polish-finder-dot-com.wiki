# Role-Based Access Control (RBAC)

## Overview
Role-Based Access Control (RBAC) is a method of regulating access to resources based on the roles assigned to users within the system. In the context of this website, RBAC ensures that users have appropriate permissions to perform specific actions, such as assigning roles, submitting polishes, or modifying database entries. This section details the design and implementation of the RBAC system.

## Roles and Permissions

### Roles
Roles represent a collection of permissions. Each role is assigned to users to grant them specific capabilities within the system. The primary roles defined in our system are:
* **Admin:** Full access to all system features, including user management, role assignment, and data modification.
* **Moderator:** Partial access that includes reviewing user submissions.
* **User:** Basic access to the system, includes the ability to create submissions and save nail polishes.
* **Guest:** Limited access, primarily for viewing.

### Permissions
Permissions are granular rights assigned to roles. Key permissions include:
* **Assign Roles:** Allows assigning and removing roles from users.
* **Submissions:** Allows submitting new polish, brand, dupe entries.
* **Modify Data:** Allows modifying existing data entries.

### Database Design

#### Tables

MORE GOES HERE LATER

### Implementation

#### Middleware for Authentication and Authorization

TODO

#### Assigning Roles to Users

TODO

## Summary

The RBAC system ensures secure and flexible access control within the polish finder website, allowing only authorized users to perform specific actions based on their roles. Admins have the ability to manage roles, maintaining control over the system's access and permissions.