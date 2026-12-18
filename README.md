🚀 Assignment 02 | Operating Systems Lab

<h1 align="center">🐧 Linux Operating System Administration</h1>

<h3 align="center">Command-Line Operations • Bash Scripting • Process Synchronization</h3>

<p align="center">
<img src="https://img.shields.io/badge/Assignment-02-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/Total_Marks-100-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ubuntu-Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

<p align="center">
<i>Exploring Linux • Automating Tasks • Managing Processes • Synchronizing Threads</i>
</p>

👩‍💻 Student Information

<table>
<tr><td>🎓 <b>Submitted By</b></td><td>Rubab Waheed</td></tr>
<tr><td>🆔 <b>Registration No.</b></td><td>242201041</td></tr>
<tr><td>📚 <b>Program</b></td><td>BS Computer Science (BSCS)</td></tr>
<tr><td>🏷️ <b>Section</b></td><td>5-A</td></tr>
<tr><td>👨‍🏫 <b>Submitted To</b></td><td>Sir Uzair Hassan</td></tr>
<tr><td>📌 <b>Designation</b></td><td>Lab Instructor, Operating Systems</td></tr>
<tr><td>🏛️ <b>Department</b></td><td>Department of Computer Science</td></tr>
<tr><td>📖 <b>Course</b></td><td>Operating Systems Lab</td></tr>
</table>

🌟 About This Project

Welcome to my Operating Systems Lab – Assignment 02!

This repository contains my completed practical work on Linux Operating System Administration, Command-Line Operations, Bash Shell Scripting, and Process Synchronization.

The assignment focuses on developing hands-on experience with Linux commands, system administration, automation scripts, process management, and concurrent programming.

🎯 Main Objective: To develop practical skills in managing Linux systems, automating administrative tasks, handling processes, and understanding synchronization mechanisms.

📌 Assignment Overview

<p align="center">
<img src="https://img.shields.io/badge/Part_1-Linux_Administration-2563EB?style=flat-square" />
<img src="https://img.shields.io/badge/Part_2-Process_Synchronization-9333EA?style=flat-square" />
<img src="https://img.shields.io/badge/10-Tasks-16A34A?style=flat-square" />
</p>

<details>
<summary><b>📂 PART 01 — Linux Administration & Practical Tool Application (95 Marks)</b></summary>

Task	Topic	Marks
01	🐧 Linux Environment & Basic Commands	10
02	📁 File & Directory Management	10
03	👥 User & Group Management	10
04	🔐 File Permissions & Ownership	10
05	⚙️ Process Management	10
06	📦 Package Management & System Administration	10
07	💻 Bash Shell Scripting	15
08	⏰ Scheduling & Automation	10
09	💽 System Monitoring & Disk Management	10
	Subtotal	95

</details>

<details>
<summary><b>🔒 PART 02 — Critical Section & Process Synchronization (5 Marks)</b></summary>

Task	Topic	Marks
10	🔄 Critical Section & Process Synchronization Prototype	5

Implementation includes:

Multithreading using Pthreads.
Shared variable manipulation.
Race condition demonstration.
Mutex-based synchronization.
Comparison of synchronized and unsynchronized execution.

</details>

🛠️ Technologies & Tools Used

<p align="center">
<img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,c,vscode" />
</p>

Technology	Purpose
🐧 Ubuntu Linux	Operating system
💻 Bash	Shell scripting
🔵 C	Concurrent programming
⚙️ GCC	C compiler
🔄 Pthreads	Multithreading and synchronization
📦 APT	Package management
⏰ Cron	Automated task scheduling
🖥️ Linux CLI	System administration
📚 Detailed Task Implementations

<details>
<summary><b>🐧 Task 01 — Linux Environment & Basic Commands (10 Marks)</b></summary>

Understanding Linux operating system and its features.
Differentiating Linux distributions and the Linux kernel.
Exploring the command-line interface.
Understanding normal users and root users.
Executing basic Linux commands.

Commands explored:

bash
pwd
ls
ls -la
cd
mkdir
rmdir
clear
whoami
uname -a
date


</details>

<details>
<summary><b>📁 Task 02 — Linux File & Directory Management (10 Marks)</b></summary>

Creating the University directory structure.
Creating Students, Teachers, Courses, and Examinations directories.
Creating and editing text files.
Copying, moving, renaming, and deleting files.
Searching files and displaying their contents.

Commands explored:

bash
touch
cat
echo
cp
mv
rm
find
grep
head
tail


</details>

<details>
<summary><b>👥 Task 03 — Linux User & Group Management (10 Marks)</b></summary>

Creating Linux user accounts.
Creating Development, Testing, and Administration groups.
Assigning users to their respective groups.
Managing passwords and account information.
Locking and unlocking user accounts.
Exploring Linux account configuration files.

Commands explored:

bash
useradd
adduser
passwd
usermod
userdel
groupadd
groups
id


</details>

<details>
<summary><b>🔐 Task 04 — Linux File Permissions & Ownership (10 Marks)</b></summary>

Understanding read, write, and execute permissions.
Exploring owner, group, and others.
Applying symbolic and numeric permissions.
Changing file ownership and group ownership.
Verifying permissions and access control.

Commands explored:

bash
chmod 755 script.sh
chmod 644 report.txt
chmod 700 private.txt
chown student:students report.txt
chgrp students report.txt
ls -l


</details>

<details>
<summary><b>⚙️ Task 05 — Linux Process Management (10 Marks)</b></summary>

Understanding processes and process identifiers.
Differentiating foreground and background processes.
Monitoring CPU and memory usage.
Managing process priority.
Starting and terminating processes.

Commands explored:

bash
ps
top
htop
kill
killall
jobs
bg
fg
nice
renice


</details>

<details>
<summary><b>📦 Task 06 — Package Management & System Administration (10 Marks)</b></summary>

Understanding Linux package management.
Updating package repositories.
Upgrading installed packages.
Installing and removing software.
Searching for available packages.
Displaying package information.

Commands explored:

bash
sudo apt update
sudo apt upgrade
sudo apt install tree
sudo apt remove tree
apt search nginx
apt show nginx


</details>

<details>
<summary><b>💻 Task 07 — Bash Shell Scripting (15 Marks)</b></summary>

Five practical Bash scripts were developed.

#	Program	Function
01	🖥️ System Information	Displays username, date, directory, and system information
02	🧮 Student Marks Calculator	Calculates total marks and percentage
03	🔢 Even/Odd Checker	Determines whether a number is even or odd
04	📂 File & Directory Checker	Checks existence, type, and permissions
05	✖️ Multiplication Table	Generates multiplication tables using loops

Concepts implemented:

Variables and user input.
echo and read.
Conditional statements (if, else, elif).
Arithmetic operations.
for and while loops.
Comparison operators.
File test operators.

Example execution:

bash
chmod +x script.sh
./script.sh


</details>

<details>
<summary><b>⏰ Task 08 — Linux Scheduling & Automation (10 Marks)</b></summary>

Understanding process scheduling.
Exploring automated task execution.
Creating and managing cron jobs.
Scheduling daily backup operations.
Understanding the five cron scheduling fields.

Commands explored:

bash
crontab -l
crontab -e


Cron examples:

bash
# Execute every minute
* * * * * /home/student/test.sh

# Execute daily at 2:00 AM
0 2 * * * /home/student/backup.sh


</details>

<details>
<summary><b>💽 Task 09 — System Monitoring & Disk Management (10 Marks)</b></summary>

Displaying filesystem information.
Checking available disk space.
Identifying directory sizes.
Monitoring memory and CPU information.
Exploring disk partitions.
Understanding mounting and unmounting.
Exploring ext4 and NTFS filesystems.

Commands explored:

bash
df -h
du -sh
free -h
lsblk
mount
umount
lscpu


</details>

<details>
<summary><b>🔒 Task 10 — Critical Section & Process Synchronization (5 Marks)</b></summary>

A C-based prototype was developed to demonstrate concurrent access to a shared resource using two threads.

Version 1 — Without Synchronization

Two threads access and update the same shared integer variable.
No mutex protection is used.
Demonstrates the possibility of a race condition.

Version 2 — With Mutex Synchronization

Uses pthread_mutex_lock() and pthread_mutex_unlock().
Protects the shared variable inside the critical section.
Ensures mutually exclusive access to the shared resource.

Mutex implementation:

c
pthread_mutex_lock(&lock);

/* Critical Section */

pthread_mutex_unlock(&lock);


Compilation commands:

bash
gcc unsynchronized.c -o unsynchronized -pthread

gcc synchronized.c -o synchronized -pthread


Execution:

bash
./unsynchronized
./synchronized


The outputs of both implementations were compared to understand how mutex locks prevent race conditions and protect shared resources.

</details>

💡 Key Learning Outcomes

Through this assignment, I gained practical knowledge and experience in:

🐧 Linux operating system administration.
📁 Command-line operations and filesystem management.
👥 User and group administration.
🔐 File permissions and ownership.
⚙️ Process monitoring and resource management.
📦 Package installation and system updates.
💻 Bash scripting and automation.
⏰ Cron-based task scheduling.
💽 Disk, CPU, and memory monitoring.
🔄 Multithreading and race conditions.
🛡️ Critical-section protection using mutex locks.
📸 Practical Demonstrations

This assignment includes practical implementations and execution evidence for the assigned activities.

The submitted work demonstrates the use of Linux commands, Bash scripts, system administration utilities, and C programs for process synchronization.

🏁 Assignment Completion

<p align="center">
<img src="https://img.shields.io/badge/Assignment-Completed-16A34A?style=for-the-badge&logo=github" />
<img src="https://img.shields.io/badge/Tasks-10%2F10-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/Submission-Ready-7C3AED?style=for-the-badge" />
</p>

Status: All ten assigned tasks have been completed, and the required assignment work has been submitted.

🙏 Acknowledgment

I would like to express my sincere gratitude to Sir Uzair Hassan, Lab Instructor of Operating Systems, for providing guidance and assigning this practical work.

This assignment provided valuable hands-on experience with Linux administration, shell scripting, process management, and fundamental operating system concepts.

👩‍💻 Author

<p align="center">
<b>Rubab Waheed</b><br>
Registration No. 242201041<br>
BS Computer Science | Section 5-A<br>
Department of Computer Science
</p>

<p align="center">
<i>"Learning by doing is the foundation of mastering technology."</i>
</p>

<h3 align="center">✨ Thank You for Visiting! ✨</h3>

<p align="center">
🐧 Linux | 💻 Bash | ⚙️ Operating Systems | 🔒 Synchronization
</p>
