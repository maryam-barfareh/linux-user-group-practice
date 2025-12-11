# linux-user-group-practice
Linux User, Group, and Permission Management Practice

This repository documents a series of practical Linux system administration tasks focused on managing users, groups, and filesystem permissions. It serves as a learning log and a reference for beginners who want to understand essential Linux administrative commands.


---

Overview

In this practice session, I worked with:

User creation, deletion, and renaming

Group creation, modification, and membership management

Directory creation and permission configuration

Sticky bit usage

Verification of user and group status via system files



---

User Management

View existing system users

sudo cat /etc/passwd

Delete an inactive user

sudo userdel <username>

Create a new user

sudo adduser dolap

Rename a user

sudo usermod -l dolaplar dolap

Verify user change

sudo cat /etc/passwd

Create another user

sudo adduser hayir

Change user password

sudo passwd hayir


---

Group Management

Create a group

sudo groupadd stuff

Rename the group

sudo groupmod -n stufflar stuff

Add users to the group

sudo usermod -aG stufflar hayir
sudo usermod -aG stufflar dolaplar

Check a user's group membership

groups hayir


---

Directory & Permission Management

Create a directory

mkdir ../stuff

Set directory permissions

sudo chmod 755 ../stuff

Add the sticky bit

sudo chmod +t ../stuff

Change the group ownership of the directory

sudo chgrp stufflar ../stuff


---

Verification Commands

Check user entry

sudo grep dolaplar /etc/passwd

Check group entry

sudo grep stufflar /etc/group

Remove a user from a group

sudo gpasswd -d hayir stufflar


---

Summary

This practice covered foundational Linux administrative operations involving users, groups, permissions, and system verification. These steps are essential for anyone learning system administration or preparing for Linux certification exams.

Feel free to use this as a reference or expand upon it in your own learning journey!