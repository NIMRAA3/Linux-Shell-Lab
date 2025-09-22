# Lab Report: Getting Familiar with the Linux Shell

## Introduction

In this lab, I explored the Linux command line to manage files and directories, display manual pages, work with hidden files, and practice basic file operations such as copying, moving, and deleting. The lab also included using output redirection and working with relative and absolute paths.



## Objectives

* Learn basic Linux shell navigation.
* Use `man` pages to understand commands.
* Create, navigate, and manage directories.
* Redirect and append command outputs to files.
* Identify and work with hidden files.
* Copy, move, and delete files and directories.



## Recommended Equipment

* Security Workstation Virtual Machine (CyberOps Workstation VM)



## Part 1: Shell Basics

### Step 1: Access the Command Line

* Logged in as **analyst** with password **cyberops**.
* Opened terminal emulator to access shell.

### Step 2: Display Manual Pages

* Used `man man` to explore sections like **Name, Synopsis, Description, Options, Files, Notes, Bugs, and Examples**.
* Used `man cp` → Learned `cp` is for copying files.
* Used `man pwd` → Learned `pwd` prints current working directory.

### Step 3: Create and Change Directories

* Verified working directory with `pwd` → `/home/analyst`.
* Created directories: `cyops_folder1`, `cyops_folder2`, `cyops_folder3` using `mkdir`.
* Verified with `ls -l`.
* Navigated to `/home/analyst/cyops_folder3` with `cd`.
* Learned:

  * `cd ~` → moves to home directory.
  * `cd .` → stays in current directory.
  * `cd ..` → moves to parent directory.
  * From `/`, `cd ..` keeps you in root because it has no parent.
* Created `cyops_folder4` inside `cyops_folder3`.
* Learned difference between **absolute paths** (`/home/analyst/...`) and **relative paths** (`./`, `../`).

### Step 4: Redirect Outputs

* Used `echo` to send text output to terminal.
* Redirected output to file: `echo "text" > some_text_file.txt` → created file with content.
* Verified contents with `cat some_text_file.txt`.
* Overwriting with `>` replaced old contents.
* Appending with `>>` preserved old contents and added new text.

### Step 5: Work with Hidden Files

* Used `ls -l` → displayed 9 visible files.
* Used `ls -la` → showed 27 files including hidden ones.
* Learned that files starting with `.` are hidden.
* Examples: `.cache`, `.config`, `.local`.
* Hidden directories are also possible with leading dot names.



## Part 2: Copying, Deleting, and Moving Files

### Step 1: Copying Files

* Used `cp some_text_file.txt cyops_folder2/`.
* Source: `/home/analyst/some_text_file.txt`
* Destination: `/home/analyst/cyops_folder2/some_text_file.txt`
* Verified with `ls` that the file existed in both locations.

### Step 2: Deleting Files and Directories

* Deleted a file: `rm some_text_file.txt`.
* Deleted a directory and contents: `rm -r cyops_folder1`.
* Verified deletions with `ls -l`.

### Step 3: Moving Files and Directories

* Used `mv cyops_folder2/some_text_file.txt .` → moved file back to home directory.
* Verified move with `ls -l`.
* Deleted folder `cyops_folder2` using `rm -r cyops_folder2/`.



## Reflection

**What are the advantages of using the Linux command line?**

* Faster execution of tasks compared to GUI.
* Provides powerful control over the system.
* Enables automation through shell scripts.
* Offers flexibility for managing files and directories.
* Essential for remote administration and server management.



## Conclusion

This lab provided practical experience with essential Linux commands and file system navigation. I learned how to use manual pages, create and manage directories, handle hidden files, redirect outputs, and perform file operations. These skills form the foundation for more advanced Linux and cybersecurity tasks.

link of file
[click here](https://github.com/NIMRAA3/Linux-Shell-Lab/blob/main/linux%20shell%20report%20lab.docx)
