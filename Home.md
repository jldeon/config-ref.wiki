# Introduction

This repository serves as an "advanced introduction" to using command-line Linux in corporate environments.  It assumes that generally you connect to your Linux machine(s) with Windows as the client.  Along the way, I will demonstrate various tricks that make the process of using this whole ecosystem more productive and less of a hassle.

The overriding philosophy of all of this is:

- Solve things once - don't repeat yourself!
- Share knowledge - make it easier for others to follow in my footsteps!
- Work within the bounds of IT - who often have policies limiting your PC experience!



# Making Windows a better ssh terminal

### Step 1: Pick a SSH client

There are a bunch of clients out there, but as of this writing, the best is probably the "Terminal" app that comes with Windows.  Windows includes most of the "standard" OpenSSH client suite as part of its command line tools, and combining that with Terminal, you can easily connect to remote machines, transfer files, etc.

Honorable mention goes to [Bitvise SSH Client](https://bitvise.com/ssh-client-download).  If you have a reason for the extra features it offers (ie, persistent SSH connections, a SFTP file browser), then it is worth looking into.  

### Step 2: Update OpenSSH

Microsoft makes updated versions of OpenSSH for Windows available [over here on GitHub.](https://github.com/PowerShell/Win32-OpenSSH/releases).  If you find that you're missing a feature or having compatibility problems connecting to a ssh server, it might be a good idea to consider upgrading to a beta or preview version of the tools.  I've run preview versions for years without any stability problems.

### Step 3: Setup SSH key

Don't you hate having to remember passwords to all of your Linux machines?  And typing them every time you want to (re)connect is a pain as well.  Many people use bad passwords, or reuse passwords in order to minimize the hassle.  But SSH keys are a much better way of solving this problem.

SSH keys are an alternative to logging in via password.  

The first step is to generate a key pair (if you don't have one already):

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

This will prompt you for a few things (a file name, and a passphrase).  The passphrase here is important - make sure it is a good one, as this is similar to the password that you'd use to unlock your password manager.  It can be long and secure, since you won't need to type it often.  But make sure you remember it!

On Windows, by default, this will create two files:

```
C:\Users\<Your Username>\.ssh\id_ed25519
C:\Users\<Your Username>\.ssh\id_ed25519.pub
```

The ".pub" file contains the **public** part of the key, and the file with no extension contains the **private** part.  You can back both of these files up somewhere (OneDrive, for instance).  The public part of the key requires no particular security.  The private part is encrypted with your passphrase, but it's still a good idea to keep it relatively private.

Realistically, most people only need one keypair for all their work activities.  **There's no need to go through these steps again unless you lose your key, or your passphrase leaks, etc**. 

### Step 4: Start the SSH agent on Windows

SSH keys are great, but you still have to type your passphrase occasionally, and if you SSH while SSH'ed, you would have to install your private key everywhere you want to SSH from.  That's where a "SSH agent" comes in handy.  

Windows has one installed by default, but it's disabled.  To turn it on:

1. Open the Start menu
2. Start typing "Services"
3. When the "Services" app pops up, click "Run as Administrator"
4. Find "OpenSSH Authentication Agent" in the list and double click it
5. Change "Startup Type" to "Automatic"
6. Click "Start"
7. Click "Apply"

Now that the agent is running, we can add our key to it:

```
ssh-add "C:\Users\<Your Username>\.ssh\id_ed25519"
```

This will prompt you for your passphrase.  Once you enter it, the SSH key will be saved.  (Permanently!?)

### Step 5: Installing the public key on the remote host

Once you've got your local machine set up, the next step is to make the remote machine trust your public key.  To do this, you want to edit `~/.ssh/authorized_keys` on the remote machine, and add a line with the contents of your "id_ed25519.pub" file.

### Step 6: SSH tricks

These are a little bit hard to explain in text, but let's give it a shot:

- Forwarding your agent - forwarding the SSH agent allows you to access your private key while SSH'ed into another machine.  This makes things like `git clone` work right even if your private key isn't installed on the remote host.
- Forwarding ports - If you have a service listening on localhost on the remote machine (ie, VNC or Jupyter, vllm, etc) then you might want a secure way of interacting with it.  The ssh client can open ports on your local machine that point to ports on the remote host.
- Establishing a proxy - If the remote host is a "bastion" or "jump" host that allows you to get through a firewall, being able to use the ssh client as a proxy might be useful.  

You can look up the ssh command line switches for each of these features, but generally I find it easier to set these options in the SSH config file.  Speaking of...

### Step 7: SSH config file

It's super annoying having to remember IP addresses and hostnames for every machine you want to SSH into.  And sometimes you want to always use the same options for multiple machines.  The SSH config file stores all this persistent info in an easy-to-edit format.

This file is located on Windows at `C:\Users\<Your Username>\.ssh\config`.  If it doesn't exist, you can create it.  The file is plain text, and can be edited with Notepad or VS Code or any other text editor of your preference.

The basic way to describe a remote host looks like:

```
Host <alias of remote>
    HostName <ip or dns name of remote>
    User <username on remote>
```

The indentation doesn't matter, although it does help separate multiple "Host"s.  

### Step 8: Learn about SFTP and SCP

The SSH client also comes with 2 file transfer utilities.  

- `scp` - or "secure copy" - good for when you want to transfer files directly from the command line, or transfer files in a script
- `sftp` - or "secure file transfer protocol" - good for when you want an interactive way to send and receive files

These utilities also obey your SSH keys, config files, etc.  So once you've set up SSH, you get these for free!

# Getting the most out of the Linux command line

At this point, we can log into our remote Linux host very quickly!  We don't need to remember IP addresses or hostnames, or even passwords!  We can copy files back and forth, as well.  Now we can focus on making the most of our environment after we log in.

### Creating your own user (and granting admin rights)

### "dotfiles" and file management

"Dotfiles" are files with names that begin with a `.`.  They can often be found in your home directory, and contain configuration information that is specific to your user.

Many of the tools I'll talk about in this section can be configured by creating a relevant dotfile in your home directory and adding configuration options.

Since these files are text, they are easy to edit and manage.

Backing up and syncing your config across multiple machines can be a pain, but with tools like Git (and Github!) you can make the whole process trivial.

This repository is designed as an example of how you could use git for this purpose!

### Shell Functions

### tmux

### pipx