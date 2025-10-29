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

Often, you will get a Linux system and only know the root login and password.  

I prefer to have a "regular" user with admin access, as it's easier to avoid making mistakes and damaging the OS this way.

To add a new user, first log in as root.  Then run:

```
# template:
adduser $NEW_USER_NAME


# example:
adduser m_jordan
```

...where `$NEW_USER_NAME` is the username you wish to use to log in as.

If you want to grant sudo (admin) rights to yourself, one pretty universal way is (again, as root):

```
# template:
echo "%$NEW_USER_NAME ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/00-$NEW_USER_NAME-sudo


# example:
echo "%m_jordan ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/00-m_jordan-sudo
```

Note the `%` right before `$NEW_USER_NAME`, as that's a little strange looking, but it's not a typo.


### "dotfiles" and config file management

"Dotfiles" are files with names that begin with a `.`.  They can often be found in your home directory, and contain configuration information that is specific to your user.  They are normally 'hidden' by default when you `ls` in a directory.

Many of the tools I'll talk about in this section can be configured by creating a relevant dotfile in your home directory and adding configuration options.

Since these files are text, they are easy to edit and manage.

Backing up and syncing your config across multiple machines can be a pain, but with tools like Git (and Github!) you can make the whole process trivial.

**git is great for config file management!**

This repository is designed as an example of how you could use git for this purpose!

For this pretty basic use case, you only really need to know a few git commands:

```
# "Clone" a repo, basically making a local copy of it
git clone <repository url> <optional directory name for your clone>

# Check to see what files have changed
git status

# See all the changes
git diff

# Add files to the next commit (ie, mark them for the next backup/checkpoint)
git add <filename> <filename>

# Make a new commit, saving the current state of the added files.  
# Will open a text editor so you can make a note about the changes
git commit

# Copy the state of your local copy to the remote you cloned from
# (ie, make a remote backup)
git push
```

### Shell Functions

Linux shell commands can be pretty complex, with lots of flags, switches, etc.  Sometimes, you might want a shortcut to help you, so you don't have to remember (and type!) all the fiddly bits.  Shell functions help a lot here!

You can put shell functions in your `~/.bashrc` if you want, or this repository has a file called `sh-func.cfg` that makes them easier to take from one system to another.

Here's an example.  Often I want to search a directory of source code, while skipping any git directories and only searching in the relevant source files.  It's possible to do this with `grep` but it can quickly become a very long command line.  

I made this shell function to speed things up:

```
function qgrep() {
    echo "----------"
    grep -IRn --exclude-dir="*\.git*" --include=\*.{java,cpp,c,cc,h,hpp,xml,py,mk,sh,jinja} --include=Makefile --include=CMakeLists.txt --include=Jenkins\* --include=Dockerfile\* "$*"
}
```

Now I can just type `qgrep` and then my search string, and not have to worry about how to include or exclude specific file types.

### tmux

`tmux` is an extremely powerful program.  It allows you to keep shell commands running while you disconnect from the Linux machine.  It also allows you to save the current state of what you are working on and resume it later.  On top of that, it can break a single Linux terminal session into as many different shell sessions as you want.

`tmux` is also pretty complex, since it has a million configuration options and preferences.  I've built the scripts in this repository to make getting started very easy.

If you install my `config-ref` repo into your Linux host, you will find that every time you log into the Linux host, you will resume the same tmux session (named `default`) Additionally, there is a shell function `tm` that will get you back into `tmux` if you quit it.


There are a ton of tmux commands, but it is enough to know the following:

- `Ctrl-a Ctrl-d` - detach from the current session.  That is, drop out of tmux so you can log out of the terminal session while tmux continues to run.
- `Ctrl-a -` - Split the current terminal (tmux calls this a "pane"), creating another
 `Ctrl-a c` - Create a new tab (tmux calls this a "window") for even more terminals

Using the mouse, you can drag the line between terminals to change how big each one is.  You can also click the names of the tabs at the top to switch between them.  The scroll wheel lets you see the history of each terminal.

### pipx

`pipx` is a handy utility for installing *other* utilities.  It makes it easy to install tools that are python based.  

We used to install these tools using `pip` directly, but this has a habit of breaking OS packages.  `pipx` creates a Python virtualenv for each tool, and installs its dependencies, making the tool available in your user's environment.

```
sudo apt-get update
sudo apt-get install pipx
```

Cool `pipx`-installable tools:

- `pipx install nvitop` - Monitor Nvidia GPU usage in realtime
- `pipx install huggingface_hub` - Use the `hf` command to log in to huggingface, download models, etc
- `pipx install --include-deps ansible` - Too big to cover here, but `ansible` is a fantastic tool for managing systems at scale

### apprise

`apprise` is a tool that can be used for sending notifications to other systems from the Linux command line.

```
pipx install apprise
```

It works great with both Slack and Teams, for instance!

[The Teams docs for apprise are located here.](https://github.com/caronc/apprise/wiki/Notify_workflows)

# Preferences & FAQ

### What does install.sh do? | Why doesn't this repo check out directly into my home directory? | Isn't the config file .tmux.conf ?

That's a preference of mine - I keep my special configuration files in their own folder, and symbolically link them from there.

Sometimes dotfiles are located in other directories (ie, under `$HOME/.config` or something like that).  I like to keep all my customizations in the same place.

But when you reach the point that you want to set up your own configuration repository, you can change the way any of this works.  This is just an example.

### Can I use this with other SSH clients?  ie, MobaXTerm?

Sure!

The Windows-side stuff will change at least a bit.  For example, a Windows GUI SSH client will probably not read the `config` file from the `.ssh` directory.  And the keypair format might be different.  The ssh-agent might not work the same, either.  Read the documentation for your client to confirm.

However, all of the Linux-side stuff will probably stay the same.  Depending on how good the SSH client is, it might have a tougher time with displaying/auto-reconfiguring some of the fancy tmux stuff.

### What's up with tmux and Ctrl-a?  Shouldn't it be Ctrl-b?

`Ctrl-b` is the default "prefix" for tmux.  The "prefix" is the keyboard shortcut that you use to say "this next keypress is a tmux command."  

I prefer `Ctrl-a` because `Ctrl` and `a` are closer together on the keyboard, and it's the default prefix for `screen`, which does something similar to `tmux`.

You can modify `tmux.cfg` in this repository to make the prefix whatever you want.  Look for the comment `# use ctrl-a as the prefix` and change it!

### Can I issue the same command to multiple tmux panes at once?

Yep, that's called "synchronize panes mode".  The easiest way to use it would be to add something like:

```
bind <key> setw synchronize-panes
```

... to the tmux.cfg file.

Where `<key>` is any key, case sensitive.  (Tip: You can prepend `C-` to the key to require the control key to be held down)
