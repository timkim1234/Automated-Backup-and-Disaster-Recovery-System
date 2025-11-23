# Automated Backup and Disaster Recovery System


## Quick Overview
Automate backups of critical files and directories.
Use incremental or differential backup methods to save bandwidth and storage.
Store backups on external drives or cloud-simulated network storage.
Schedule recurring backups using cron.
Implement secure data transfer using SSH/NFS/Samba.
Create a Disaster Recovery (DR) runbook outlining full restoration steps.


## Installation
## Step 1: Install Rsync on the Local Server

## To start off, ensure that rsync is installed. In this example, we will install rsync on the local server (Ubuntu 20.04) as follows:


```bash

sudo apt update && sudo apt upgrade -y
 ```
 ![install](screenshots/installation.png)

##
## Once installed, start and enable the rsync service.
```bash
$ sudo systemctl start rsync 
$ sudo systemctl enable rsync 
 ```

##

## To confirm that rsync is installed, run the command:
```bash
$ rsync –version
 ```
 ![version](screenshots/version.png)
 ##


## Step 2: Install and Configure Rsync on the Destination Server
 In addition to installing rsync on the source or local server, we also need to install it on the destination server or cloud server. To install rsync on CentOS 8, use the DNF package manager as follows:
```bash
$ sudo dnf install rsync rsync-daemon
```

![daemon](screenshots/daemon.png)
##

## Once installed, confirm it is installed with the following:
```bash

$ rpm -qi rsync
 ```
##
## And confirm the rsync daemon is running.
```bash
$ sudo systemctl status rsyncd
 ```
![status](screenshots/status.png)

## If SELinux is enabled, configure the Boolean setting as follows:
```bash

$ setsebool -P rsync_full_access on
```
## Next, configure the firewall to allow rsync service:
```bash

$ sudo firewall-cmd –add-service=rsyncd –permanent
$ sudo firewall-cmd –reload
```
![boolean settings](screenshots/boolean.png)
##

## Step 3: Test the Configuration
```bash

$ sudo rsync -avz -e ssh SOURCE_DIRECTORY DESTINATION_IP::backup
```
![configure](screenshots/configure.png)

## Step 4: Automate the Backup Process
generate an SSH keypair as follows:
```bash
$ ssh-keygen
```
This generates both a public and private key which are cryptographic keys that are saved in the directory.

```bash
.ssh
```
![automate](screenshots/automate.png)
##

## Now, we are going to create a shell script that will contain the backup command.
The first line starts with a shebang header — a signature of all shell scripts — followed by the backup command.
```bash
#!/bin/bash
rsync -avz -e ssh /home/jumpcloud/data/  user@’173.82.255.207′:/home/user/backup
```

Save the script and exit. Next, make the shell script executable:
```bash

$ chmod +x backup.sh
```
![backup](screenshots/backup.png)
##

## The last step is to automate the running of the script using a cron job. To create a cron job, issue the command:
```bash

$ crontab -e
```
![crontab](screenshots/crontab.png)

## To simulate the file synchronization, we added two additional files in our 
```bash
$ cat /var/log/syslog log
```
![simulate](screenshots/simulate.png)