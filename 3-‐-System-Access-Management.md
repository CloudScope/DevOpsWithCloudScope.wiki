System access management is a critical aspect of Linux administration, ensuring that users have the appropriate permissions and access to resources while protecting the system from unauthorized access. Here are some important notes on Linux system access management.

# 1. User Accounts and Groups
**User Accounts**: Each user on a Linux system has a unique account identified by a username and a numeric user ID (UID). Regular user accounts typically have restricted permissions, while the root account has unrestricted access to all system resources.

**$ sudo useradd username**

EX:

Create User:

`$ sudo useradd -m user1`

Set user Password`

`$ sudo passwd user1`

Create user with password with single command:

`$ sudo useradd -m user1 -p PASSWORD`

`$ sudo useradd -r -s /sbin/nologin user1`

`-r`: This flag creates a system account, which is typically used for system processes.

`-s`: /sbin/nologin: This specifies that the user cannot log in interactively.

`$ sudo useradd -m user1`

`-m`: Creates the user's home directory if it does not exist. The home directory will be located at /home/user1

Verify the User Creation:

Check the user's details:

`$ id audit_member`

Check the home directory:

`$ ls -ld /home/audit_member`


**Groups**: Users can belong to one or more groups. Groups allow administrators to manage permissions for multiple users efficiently. Each group is identified by a group name and a numeric group ID (GID).

**$ sudo groupadd group_name**

EX:

`$ sudo groupadd group1`

Add user to a group:

`$ sudo usermod -a -G group_name user_name`

`$ sudo usermod -a -G group1 user1`

**Default Group**: When a user is created, a primary group is automatically assigned. Users can also be added to secondary groups for additional permissions.

