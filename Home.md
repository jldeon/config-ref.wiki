# Introduction

This repository serves as an "advanced introduction" to using command-line Linux in corporate environments.  It assumes that generally you connect to your Linux machine(s) with Windows as the client.  Along the way, I will demonstrate various tricks that make the process of using this whole ecosystem more productive and less of a hassle.

The overriding philosophy of all of this is:

- Solve things once - don't repeat yourself!
- Share knowledge - make it easier for others to follow in my footsteps!
- Work within the bounds of IT - who often have policies limiting your PC experience!

# Making Windows a better ssh terminal

## Portable installs

## SSH clients

There are a bunch of clients out there, but as of this writing, the best is probably the "Terminal" app that comes with Windows.  Windows includes most of the "standard" OpenSSH client suite as part of its command line tools, and combining that with Terminal, you can easily connect to remote machines, transfer files, etc.

Honorable mention goes to [Bitvise SSH Client](https://bitvise.com/ssh-client-download).  If you have a reason for the extra features it offers (ie, persistent SSH connections, a SFTP file browser), then it is worth looking into.  

## Updating OpenSSH

Microsoft makes updated versions of OpenSSH for Windows available [over here on GitHub.](https://github.com/PowerShell/Win32-OpenSSH/releases).  If you find that you're missing a feature or having compatibility problems connecting to a ssh server, it might be a good idea to consider upgrading to a beta or preview version of the tools.  I've run preview versions for years without any stability problems.

## SSH keys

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

## SSH agent on Windows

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