# Introduction

`git` is a fantastic tool for managing code and text.  This document is intended to give an introduction to the most common workflows, so that you can understand how to use it effectively.  git has a million features, and as with most geeky tools, there's a million ways to do the same thing.  Take the examples here as a starting point, and as you learn and grow with the tool, you may find workflows that work better for you!

## Historical Note

git was created by Linus Torvalds - because of a feud.  

The Linux kernel at the time was using a proprietary source control system - BitKeeper.  The company behind BitKeeper gave the Linux Kernel project a free (as in 'free beer' not 'free speech') license to use their software for kernel development.  However, when the relationship soured, they pulled the free license, and that caused chaos for the Linux Kernel developers.

Linus can be quite... picky about his tools, and didn't like any of the existing source control options at the time.  Instead, he opted to write his own.  

**Why mention this?**  git is very much a community effort based on one person's requirements for a particular project.  If you're familiar with "The Cathedral and the Bazaar," then you will recognize it as a "Bazaar" style project.  If you're having trouble understanding why some of these commands seem strange, disorganized, or hard to remember - that's probably why!

# Terminology

- Repository (repo) - a group of files whose history is managed by git
- Clone - a copy of a git repository.  Usually contains all the files in the repository and all their history.  
- Commit - a set of changes that git has saved.  Commits form a tree structure that tracks the history of files in a repository.
- Branch - a parallel, linear set of commits.  Branches begin at a commit and "branch off" to support new development.  They may be long lived (ie, the "main" branch) or short lived (ie, a bug fix or feature oriented branch)  They are identified by a "branch name."
- Merge - the act of combining two branches to resolve differences between them.  A merge might signal the end of a branch, or an update to a work-in-progress feature branch.
- Checkout - an overloaded term, but in the context of git, it means to switch your local copy between different branches.
- Pull - to get the latest changes, often from the place you cloned the repo from (often a git server like GitHub)
- Pull Request (PR) - a GitHub term.  Typically a request to merge a feature branch into the main branch.  A discussion thread is created to talk about the changes and make the merge process smooth.
- Push - submit your latest changes, often to the place you cloned the repo from (again, usually a git server)
- Mirror - to create a copy of a git repository somewhere else, with the intention of keeping up to date with the latest changes in the original copy.
- Fork - to create a copy of a git repository somewhere else, with the intention of diverging from the original copy in some way.


# Why use git?

git is a "distributed version control system" - or, in simpler terms, it's a "time machine and conflict management tool for text files."  

While it's generally used for code, git can manage any sort of plain text file.  It's not particularly great at non-text files, so try to avoid storing things like images, movies, compressed (zip) files, Word/PowerPoint docs, etc in git.  It just isn't designed for this, and will do a poor job compared to other tools.

Some common problems that git solves include:

- If you've ever been working on a coding project, gotten to a "stable" point, then made a breaking change - oops!  What if you could go back to the state where it was working?
- If you're working with a bunch of other people on a coding project, and two people edit the same file.  How do you manage resolving the differences in the files?  What if there was a tool that simplified that process?
- If your code needs to serve multiple purposes at the same time, that can be a challenge.  Say you need to release a stable version while you're working on some new features.  Or two different people are working on two different features at the same time.  

# Getting started

There are two ways to get started with git.  

## Getting started: from scratch

One is if you are starting a new git repository from scratch.  You just created some text files, and you want to start tracking history and/or work collaboratively with them.

### Command line

```
cd path/to/your/files
git init .
```

This creates a fresh repository in the current directory.  You are now ready to use git!

### Web GUI

Look for a "plus" sign.  On GitHub-based web GUIs, it's usually in the upper right hand corner.  The GUI will walk you through the process, and even typically help you configure your local git settings to work with the new remote repository.

-

Regardless of how you create repos, **do it often!**  git repositories are typically free (or if cloud-hosted, the limits tend to be very high) and don't take up much disk space.  

## Getting started: by cloning an existing repository

Most of the time, you are likely to be working with a repository that already exists.  Chances are good you are getting it from someplace like GitHub or GitLab.  Usually, the web UI will give you instructions for how to clone the repo.

The typical command line form looks like:

```
git clone <repository URL>
```

**Should I use the http or ssh URL?** - If the repos is public (ie, found it on github.com), you're just planning on reading or compiling the code, or making local edits that you never share with others, then the http URL is generally fine.  However, if you're using a private repository, you plan on making contributions, etc - you'll want to use the SSH URL.  The reason is that the SSH URL will generally support authentication, and http doesn't.  If you pick the wrong URL, don't worry!  You can fix it later.

**Note that every clone of a git repo is the whole repo!**  You don't *need* a server to use git.  The "git" tool isn't a client or a server - it's technically both!  Having a git server is like using a cloud storage tool (ie, OneDrive).  The server keeps a backup copy of your repository, and it serves as a hub for collaboration, but every person who clones your repository has the full power of git at their disposal.

# Simple workflow for private repos

If you're just working on your own, and nobody else is really depending on what you're working on, the workflow for git can be pretty simple. 

Once you have some interesting or useful changes to your file(s), you can **commit** those changes whenever you're ready.  

```
# To add a new file to be tracked, or to mark a changed file to be committed:
git add path/to/myfile.txt
# To move a file and retain the history:
git mv path/to/oldfile.txt path/to/newfile.txt
# To remove a file, but keep it in git's history:
git rm path/to/badfile.txt

# Check the status - what's changed?  What's 'staged' for commit?
git status

# Once you've added/removed/changed whatever you wanted to, commit.
# If you're at the command line, this will open your editor to type 
# a commit message.
git commit

# If you are storing a copy of the repo on a server, like GitHub, etc:
git push
```

If you're using a GUI tool, the flow is similar, but you'll be doing more clicking and less typing.

**When should I commit?** Always!  There's basically no penalty for committing.  Think of it like "super saving" - you're creating a checkpoint you can go back to anytime.  So if you did something interesting, fixed a bug, added a feature, made some progress, etc...  Commit it!

**When should I push?**  Pushing is like creating a backup copy of your local changes.  It also serves as a "publishing" step.  So you want to push pretty often, but generally only when you're comfortable with other people looking at what you did.  It's a little harder to undo mistakes you may have made once they're pushed.  In the "private repo" case, you can push as often as you like.

# Playing nice with others!

git supports multiple different work efforts going on at the same time.  At any point in the history of your repository, you can "branch" and create an independent set of commits.  (The term "branch" comes from the tree model of source control - the main branch in a repository is often referred to as the "trunk")

In our previous example, since we had a private repo and nobody depending on it, we didn't have to think about branching and merging.  We could just commit to the default branch, and the history of our repository was linear.

Once things get more complicated, the situation changes.

## Branching + Pull Requests

Branch organization is up to the people involved in any given project, so it can vary wildly.  However, one popular method is called the "GitHub Flow:"

- There is one "trunk" branch (it could be called main, mainline, trunk, etc) that represents the latest code
- There are short lived "feature" branches (with whatever naming scheme) where people do new work, upload it to the git server, and then discuss the changes in a Pull Request (PR)

The command line flow for this looks like:

```
# Assuming the "trunk" branch is called "main"

# Checkout the trunk branch
git checkout main
# Get the latest code from the git server
git pull
# Create a new feature branch
git checkout -b my-new-feature

# Do whatever work you need to!  Edit files, add/remove, etc!

# Commit your changes once, or many times!
git commit

# Once the work is ready for review, push your new branch
git push
# You can make changes, new commits, etc with more `git commit` and `git push` commands.
# When the code is ready for review, use the web interface to start the PR!
# Once everyone loves your changes, the PR is merged, and your branch is deleted!

# Start working on the next new feature:
git checkout main
git pull
git checkout -b my-new-feature-2

# and so on and so forth...
```

## Merging

This is all fine and good if things aren't particularly busy in the repository.  What happens if `main` moves on while you're doing your work?  What if someone else modifies the same file you did, and now you have to figure out how to make both things happen at the same time?

Enter merging:

```
git checkout -b my-new-feature

# Do some work...

git commit
git push

# Oops!  The main branch moved on!  What now?
# Let's get the latest changes.  Since we're on the branch 'my-new-feature'
# we have to be specific about what we want to pull:
git pull origin main

# Now let's bring those changes into our branch:
git merge origin/main
```

If none of the new changes in `main` conflict with the changes in `my-new-feature`, this process is easy.  If there is a "merge conflict," I suggest using a GUI tool to resolve them and then commit the merged version afterwards.  

A couple more advanced topics!

git also supports something called "rebasing."  While "merge" says "take the new changes from `main` and put them on top of the changes in `my-new-feature`," rebasing means "go back in time to before any changes were made in `my-new-feature`, then move forward on the `main` branch, then replay the changes in `my-new-feature` on top.  Technically, though, this rewrites history, so it's best if used before you push your branch for others to see.

There is also "cherry picking."  Cherry picking is where you take only *part* of the changes in one branch and put them into another.  You might do this if you're working towards a stable release, but you need to grab a bug fix in another branch without taking the feature that branch was working on.

# Oops, I made a mistake...

No worries!  git is a time machine, remember?  Everything about your repository is stored in the hidden folder `.git` in the top level of your clone.  Before you start mucking about to try and fix things, make a backup copy of the whole source tree, including that directory.  Then you can bend time to your will as much as you want without worrying about losing any work.

## I made a commit, but I screwed it up

If you haven't pushed the commit to the remote server, then you can just amend it:

```
# Make your fixes in your local copy...

# Add or remove things to be committed:
git add changed-file.txt
# This will edit the previous commit to include any new changes,
# and give you another shot at the commit message.
git commit --amend
```

If you already pushed, the best path forward is just to make a new commit with your fixes and push that.  Otherwise, you'd be rewriting history, and that gets messy.  

## I made some changes, but I need to go back to the way things were at the last commit.

There's a couple of ways of doing this.  


### Option 1: git stash

If you think you might want the things you changed in the future, you can use:

```
git stash
```

This will ball up all the changes you've made to files, and stick them somewhere safe for now.  It then reverts any changes you made.  (It won't delete new files you created, though)  

If you need these changes again in the future:

```
git stash pop
```

You can also get a list of the things you have stashed with `git stash show` - and even export them, or see the changes, etc.

### Option 2: git reset

If you're up the creek, and you just want to throw away the changes you made and start over from the last commit:

```
git reset --hard HEAD
```

This will take you back to the last commit.  **Whatever you changed will be gone forever!**

If you want to go back even further, no problem!

You can view the history of commits:
```
git log
```

Each commit has a hash (a long string of hex digits, 0-9 and/or a-f).  Instead of using `HEAD`, use one of those values instead.  You'll travel back in time to the state of the repository at that point.

If you want finer grained control over how far back you move, use:

```
git reflog
```

The `reflog` contains more detailed steps that are specific to your clone of the repo..  Stuff like when you changed branches, or other git commands you may have run.  So if you panic and hit the wrong button, you can use `reflog` and `reset` to undo it.


## I meant to do my work on a feature branch, but I did it on the trunk instead!

If you haven't committed already, the easiest way to fix this is:

```
# Put your uncommitted changes in the stash:
git stash
# Create and checkout a new feature branch:
git checkout -b my-feature-branch
# Pop the stashed changes:
git stash pop
```

If you did commit already, then it's still fixable!

```
# Create and check out a new feature branch:
git checkout -b my-feature-branch
# Switch back to the trunk:
git checkout main
# Get the hash of the last "good" commit on main:
git log
# Travel back in time to before you put those commits on the trunk:
git reset --hard <hash-of-last-good-commit-on-main>
```
