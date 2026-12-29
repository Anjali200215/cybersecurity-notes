# 🐧 Linux Basics

## What is Linux?
Linux is a free, open-source operating system. 
Most servers, security tools, and cloud systems 
run on Linux.

**Real life example:** Windows is like a ready-made 
furnished flat. Linux is like an empty flat where 
you control and customize everything.

## Why Linux for Cybersecurity?
- Most servers in the world run Linux
- Popular security tools run on Linux (Kali Linux)
- Gives full control through the command line
- Logs are easy to read and analyze

## Basic Linux Commands

### Navigation
| Command | What it does |
|--|--|
| pwd | Shows your current location |
| ls | Lists files and folders |
| cd foldername | Moves into a folder |
| cd .. | Goes back one folder |

### Files and Folders
| Command | What it does |
|--|--|
| mkdir name | Creates a new folder |
| touch file.txt | Creates an empty file |
| cp a.txt b.txt | Copies a file |
| mv a.txt b.txt | Moves or renames a file |
| rm file.txt | Deletes a file |
| cat file.txt | Shows file contents |

### System and Network
| Command | What it does |
|--|--|
| whoami | Shows current user |
| ip a | Shows IP address and network info |
| ping google.com | Tests connection to a host |
| ps | Shows running processes |
| sudo | Runs a command as administrator |

## Linux File Structure
- **/** : Root, the top of everything
- **/home** : User files
- **/etc** : Configuration files
- **/var/log** : Log files (very important for SOC!)
- **/bin** : Basic commands

## File Permissions
Every file has 3 types of permissions:
- **r** = read
- **w** = write
- **x** = execute

For 3 groups: **Owner, Group, Others**

Example: `rwxr-xr--`
- Owner can read, write, execute
- Group can read, execute
- Others can only read

Change permissions with: `chmod`

## Why this matters for SOC Analysts
- Logs are stored in /var/log
- Many attacks target Linux servers
- Analysts use commands to search logs
- Understanding permissions helps detect 
  unauthorized access (Least Privilege)
