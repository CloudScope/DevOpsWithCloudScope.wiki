System access management is a critical aspect of Linux administration, ensuring that users have the appropriate permissions and access to resources while protecting the system from unauthorized access. Here are some important notes on Linux system access management.

# 1. User Accounts and Groups
**User Accounts**: Each user on a Linux system has a unique account identified by a username and a numeric user ID (UID). Regular user accounts typically have restricted permissions, while the root account has unrestricted access to all system resources.

**$ sudo useradd username**

EX:

Create User:

`$ sudo useradd -m user1`

Set user Password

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

Delete a group:

`$ groupdel group_name`

`$ groupdel group1`

**Default Group**: When a user is created, a primary group is automatically assigned. Users can also be added to secondary groups for additional permissions.


# 2. Permissions and Ownership

File Permissions: Linux files and directories have three types of permissions—read (`r`), write (`w`), and execute (`x`)—for three categories of users: owner, group, and others. These permissions control who can access or modify files.

**Ownership**: Every file and directory in Linux is owned by a user and a group. Ownership determines who can set permissions and access the file.

**Changing Permissions**: Use `chmod` to change file permissions.

**Changing Ownership**: Use `chown` to change the ownership of files and directories.

File Permissions in Linux refer to the access rights assigned to files and directories in the Linux operating system. These file permissions in Linux can be used to control the ability of users and processes to read, write, and execute files on the system.

Three basic types of permissions can be assigned to a file or directory in Linux:

**Read Permission (r )**:

This type of file permission in Linux grants the user or the group the ability to view the contents of a file or directory.

**Write Permission (w)**:

This type of file permission in Linux grants the user or group the ability to modify or delete a file or directory. Users or a group can have the ability to add, remove, and rename files stored in a directory if they have write permission. Think about a situation where the user needs to have write access to a file but not to the directory where it is stored. The contents of the file can be changed. However, the user won't be able to rename the file, move it, or delete it from the directory.

**Execute Permission (x)**:

This type of file permission in Linux grants the user or group the ability to execute a file or change it into a directory. If the read and write permissions are set, you might still be able to view and modify the program code without the execute permission, but in Linux, you won't be able to run it.

EX-1:

`$ ls -al file.txt`

`output`: `-rw-rw-r-- 1 ubuntu ubuntu 0 Aug 17 09:39 file.txt`

Explanation:

`-` : Type of file. Here its a file.

`rw-`: Indicates that the user ubuntu can perform read, write.

`rw-`: Indicates that the user group ubuntu and the members can perform read and write.

`r--`: indicates that the other members can perform read.

EX-2:

`drwxr-xr-x 2 root   root   4.0K Aug  1 16:30 test`

`d` : Type of file. Here its a directory.

`rwx`: Indicates that the user root can perform read, write and execute.

`r-x`: Indicates that the user group root and the members can perform read and write.

`r-x`: indicates that the other members can perform read and execute.

# How to Manage Permissions?

### Managing Permissions in Absolute Mode in Linux

Linux provides the absolute (Numeric) mode as a means of modifying file and directory permissions. Each file permission (read, write, and execute) is given a number using this method, which sets file permissions using numerical values. The level of permission for a file is determined by adding the values of its permissions.

Each access level (read, write, execute) has an octal value:
![image](https://github.com/user-attachments/assets/5252b3c3-0b36-4266-a247-98fc20212d3d)

Each Entity has a particular position in the code:

![image](https://github.com/user-attachments/assets/3b0ba6f5-1125-46e2-9eb0-88811a1337fa)

