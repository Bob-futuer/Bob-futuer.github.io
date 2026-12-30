---
layout: post
title: "Linux Basics Notes: File Permissions"
date: 2026-12-30 10:00:00 +0800
categories: linux
---

1. Information required before establishing an SSH connection, and why it is needed
You need to know: the initial username, the IP address, and the user password.
These three pieces of information are used to verify whether a login attempt is unauthorized;
they serve as authentication credentials for the system, preventing unauthorized users from gaining access.

2. What state should the Ubuntu system be in, and how can this be verified?
The Ubuntu machine must be powered on for a remote connection to succeed. Furthermore,
the initial system installation and configuration must be completed before an SSH connection can be established.
Once you reach the system boot/login screen—indicated by the appearance of a user login prompt—the system is in the correct state.

3. How to troubleshoot connection issues
If the connection fails, first verify that the SSH service on the Ubuntu system is functioning correctly.
Ensure that the password is entered accurately; note that it is normal for no characters to appear
on the screen while typing—simply continue entering the password.
Next, check that the SSH client on your local machine is properly installed and configured.
Finally, confirm that the Ubuntu IP address you are using is correct; ensure that
you have not mistaken a broadcast address or a subnet mask for the actual IP address.

![检查 Ubuntu 的 SSH 服务状态](/assets/images/2026-12-28-084718.png)
This is a screenshot showing the check of the SSH service on an Ubuntu machine; the expected status is "active."

![alt text](/assets/images/2026-12-28-085115.png)
This is a screenshot to verify that port listening is functioning correctly and 
to check whether the service port has been modified; you should see port 22.

Where can I get the username and port?
The username is obtained during the system installation/boot process.
![alt text](/assets/images/2026-12-28-085829.png)
Port retrieved via query

![alt text](/assets/images/2026-12-28-085902.png)
Under 'ens33'—which represents the network interface—the address '192.168.148.128' (following 'inet') is the IP address of the Ubuntu system.

3. After entering the connection command on Windows, a fingerprint confirmation prompt appears
during the initial connection—what is it, and why should you confirm it?
This is a system prompt that appears during the first connection attempt from an external machine
(when no SSH key has been configured yet); 
confirming it associates that external machine with your Ubuntu system as a trusted/recognized device.

![alt text](/assets/images/2026-12-28-090928.png)
On Windows, the fingerprint-related files for Ubuntu are located in the `.ssh` folder 
within your current user directory on the C: drive.
This folder contains the machine's public key.

![alt text](/assets/images/2026-12-28-092135.png)
Run the command `ssh-keygen -t ed25519 -C "ubuntu"` in a local PowerShell terminal on Windows.
The expected outcome is a notification confirming the successful generation of the key pair.
In practice, the output displayed the location where the keys were saved, along with an ASCII art representation of the key.
During the process, the system indicated that a key file already existed on my local Windows machine and 
asked whether I wanted to overwrite it; I chose to proceed, allowing the newly generated key to replace the existing file.

In the Ubuntu terminal, I used `ls -l` to check for the existence of an `.ssh` directory in the current user's home directory, 
then navigated into it using the `cd` command. Next, I used `ls -la` to verify whether an `authorized_keys` file existed 
within the `.ssh` directory, and finally, I used the `vim` editor to add the public key to the `authorized_keys` file.

1. When generating a key pair, where are the public key and private key left? Who can see the private key?
The private key stays in Windows and the public key stays in Ubuntu. Users on Windows should be able to
view the private key with administrator rights.

2. Why use public key authentication instead of transferring the private key?
Think of a public key as a lock on your home—it is visible and accessible to others.
A private key, on the other hand, is like the actual key—it should only be held by the owner.
Therefore, the private key must remain on your local Windows machine;
it should never be shared, transferred, or exposed to a public network. The public key, however, is transferred to
the Ubuntu machine to serve as a means of identity verification for anyone attempting to connect to it.

3. How should the public key be added to the `~/.ssh/authorized_keys` file on Ubuntu?
I use a rather manual approach: I navigate step-by-step to the directory containing `authorized_keys`,
and then use the `vim` editor to paste the public key into the file.

4. Why are the permissions for the `~/.ssh` directory and the `authorized_keys` file important?
When you run the `ls -l` command, you will see that the `authorized_keys` file within the `~/.ssh` directory is set
so that only the owner has read and write permissions, while the group and other users have no permissions at all.
Since these keys serve as a means of identity verification, they must be protected against unauthorized modification.
If other users have permission to modify the file, the Ubuntu server will ignore it, rendering the key configuration invalid.

![alt text](/assets/images/2026-12-28-143548.png)
After logging out and logging back in via SSH, I no longer need to enter a password; the connection is established immediately.

When switching from password-based authentication to key-based authentication, how does an SSH client know which private key to use?
By default, the SSH client will search for key files in the `C:\Users\admin\.ssh` directory, 
continuing until it finds one that successfully pairs with the corresponding public key on the Ubuntu system.

How can you verify that a login was indeed performed using a key rather than a password (i.e., to ensure 
it wasn't just a case of a password login happening to succeed)?
When you run the command `ssh user@ip`, you do not see a `password:` prompt.

If it still prompts for a password, how can you tell whether it’s because the private key isn’t being used, 
or because Ubuntu hasn’t recognized the public key?
Check the `.ssh` directory within your user folder on the Windows machine to see if a file like `id_ed25519` exists. 
Then, check the `authorized_keys` file located in the `.ssh` directory within your user folder on the Ubuntu system 
to verify that the public key has been added to it.

Create a project directory named `lab` in your home directory (`~/lab`), create a file inside it, and then examine the permissions, 
owner, and group for both the file and the directory—and consider why they are set the way they are.
Use `mkdir -p lab` to create the directory.
Then, use `cd lab` to enter the directory.
Use `touch test.txt` to create a file.
While inside the `lab` directory, use `ls -l` to view the permissions, owner, and group of the file.
Use `cd ..` to move to the parent directory of `test.txt`, then use `ls -l` to view the permissions, owner, and group of the `lab` directory.

![alt text](/assets/images/2026-12-28-145408.png)
The directory `~/lab/lab` has permissions of `drwxrwxr-x`, with `xiuluo` as both the owner and the group.

![alt text](/assets/images/2026-12-28-145633.png)
The file ~/lab/test.txt has permissions of -rw-rw-r--; its owner is xiuluo, and it belongs to the group xiuluo.

When folders and files are created, the currently logged-in user—in this case, 'xiuluo'—becomes their owner. 
Furthermore, when a system user is created, the system automatically generates a user group with the same name (unless otherwise specified); 
consequently, any files or folders created by that user are, by default, assigned to that same-named user group.

Which commands would you use to create a directory and a file?
Use `mkdir -p` to create a directory, and the `touch` command to create a file.

Which command can be used to view permissions, owner, size, and timestamp all at once?
Use `ls -lh`

What do the individual characters in strings like `-rw-r--r--` or `drwxr-xr-x` signify?
In `-rw-r--r--`, the initial `-` indicates that this is a regular file. The `r` stands for read permission, 
and `w` stands for write permission. The middle three characters, `r--`, indicate that users in the file's associated 
group have only read permission, while the final three characters, `r--`, indicate that other users also have only read permission for this file.
In `drwxr-xr-x`, the leading `d` indicates that this is a directory. The first set of three characters, `rwx`, shows that 
the file owner has read, write, and execute permissions. The middle set, `r-x`, indicates that users in the associated 
group have read and execute permissions, while the final set, `r-x`, indicates that other users have read 
and execute (access/entry) permissions for this directory.

![alt text](/assets/images/2026-12-29-145839.png)
Many websites will reject `curl` commands; you must disguise your request as coming from a web browser in order to retrieve page content.

![alt text](/assets/images/2026-12-29-150239.png)

![alt text](/assets/images/2026-12-29-150508.png)
What I did: Attempted to disguise a `curl` request as one coming from a web browser.
What I saw: `syntax error near unexpected token '('`
What I learned: I missed an 'l' in the command `curl`; additionally, an extra `"` character after the `-A` flag caused 
the User-Agent string—which contains parentheses—to not be properly enclosed within quotation marks.


























