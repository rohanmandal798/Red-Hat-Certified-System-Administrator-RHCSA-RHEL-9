# Learning Objectives
	2.1 Exploring Server Requirements
	2.2 Performing a Basic Installation
	2.3 Installing with Custom Partioning
	2.4 Logging into the Server
	2.5 Deploying RHEL in Cloud

## 2.1 Exploring Server Requirements
### Requirements depend on the type of installation:
- Physical, cloud, or virtual
- With or without GUI
- What you are going to do with the server
### Requirements for installing a virtual machine in this class:
- 2GIB of RAM
- 20GiB of disk space
- Network connection
- Optical drive or access to DVD ISO

## 2.2 Performing a Basic Installation
**1. Boot from RHEL ISO**
1. Start your RHEL virtual machine in VMware.
    
2. Wait for the boot menu.
    
3. Select **Install Red Hat Enterprise Linux 10**.
    
4. Press `Enter`.
    
5. Wait for the Anaconda installer to load.
    

**2. Select Installation Language**
- Select **English (United States)**.
    
- Click **Continue**.
    

**3. Installation Summary**

You will see the main installation configuration screen.

Configure these options:

| Setting                  | Recommended configuration      |
| ------------------------ | ------------------------------ |
| Language Support         | English                        |
| Time & Date              | Asia/Kathmandu                 |
| Keyboard                 | English (US)                   |
| Installation Destination | VMware Virtual Disk            |
| Software Selection       | Server with GUI                |
| Network & Host Name      | Enable Ethernet                |
| Root Password            | Set a strong password          |
| User Creation            | Create your administrator user |

**A. Installation Destination**
1. Click **Installation Destination**.
    
2. Select your VMware virtual disk.
    
3. Select **Automatic** storage configuration.
    
4. Click Done.
    

For RHCSA, you should later practice manual partitioning and LVM separately.

**B. Software Selection**
Choose:

- Base Environment: **Server with GUI**
    
- Additional Software: Leave default.
    

This gives you a graphical desktop for easier initial learning.

**C. Network & Hostname**

1. Click Network & Host Name.
    
2. Turn Ethernet ON.
    
3. Set hostname:
    

```
rhel10-lab.local
```

4. Click Apply.
    
5. Click Done.
    

**D. Root Password**

Set your root password.

Example username for your lab:

```
root
```

Create a strong password and keep it safe.

**E. Create User**

Create your normal administrator account.

Example:

```
Full Name: Rohan
Username: rohan
```

Enable **Make this user administrator**.

**4. Begin Installation**
1. Review all settings.
    
2. Click **Begin Installation**.
    
3. Wait for installation to finish.
    
4. Click Reboot System.
    

**Important:** Disconnect the ISO from VMware's virtual CD/DVD drive after installation, or ensure the VM boots from its virtual hard disk.

**5. First Boot Configuration**
After reboot:

1. Accept the license agreement if prompted.
    
2. Complete initial setup.
    
3. Log in using your created user.
    
4. Open Terminal.
    

## 2.3 Installing with Custom Partioning
### Using Custom Partitioning
- Linux servers typically use multiple storage volumes
	- Partitions are the base solution for offering multiple separated storage areas
	- Logical volumes can be used as an alternative for partitions and are discussed in Lesson 19
- A small partition containing all that is required for booting
- A root partition containing operating system essential files
- Other file types that are often organized on dedicated partitions:
	- Log files
	- User home directories
	- Server document roots
	- Container images and more
## 2.4 Logging into the Server
- To work on Linux, you'll need to identify yourself by logging in using a user account
- A user account is created when the server installs.
	- Some servers have a root user account with unlimited access privileges
	- Some servers only have a regular user account that can perform administrative tasks using sudo
	- Some servers have both
- Avoid logging in as root, because it has a higher risk of security-related problems
## 2.5 Deploying RHEL in Cloud
- Using RHEL in cloud is different
	- In cloud, RHEL is deployed, not installed
	- The cloud provides the boot procedure, not Linux
	- Different procedures are used by different cloud providers
- In this class, using cloud instances is not recommended