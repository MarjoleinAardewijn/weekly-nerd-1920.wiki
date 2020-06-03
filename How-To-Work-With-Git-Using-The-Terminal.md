In this article we will discuss how you can work with Git using your terminal.

# Table of Contents

* [Installing Git](#Installing-Git)
  * [Installing Git on macOS](#Installing-Git-on-macOS)
  * [Installing Git on Linux](#Installing-Git-on-Linux)
  * [Installing Git on Windows](#Installing-Git-on-Windows)
* [Clone a Git Repository](#Clone-a-Git-Repository)
* [Working With Branches](#Working-With-Branches)
* [Committing Changes](#Committing-Changes)
* [Pushing To Remote Repository](#Pushing-To-Remote-Repository)
* [Pulling From Remote Repository](#Pulling-From-Remote-Repository)
* [Fetching](#Fetching)
* [Working With Submodules](#Working-With-Submodules)

# Installing Git

Before you can work with Git in your terminal you first need to install it. You can do this for your operating system as described below.

## Installing Git on macOS

The easiest way to install Git on a Mac is to install the Xcode Command Line Tools. On Mavericks (10.9) or above you can do this simply by running `git` in the terminal the very first time.

```
git --version
```

If you haven't installed it yet you will be prompted to install it.

## Installing Git on Linux

You can installing Git on Linux through the package management tool that comes with your distribution. If you’re on Fedora (or any closely-related RPM-based distribution, such as RHEL or CentOS), you can use `dnf`:

```
sudo dnf install git-all
```

If you’re on a Debian-based distribution, such as Ubuntu, try `apt`:

```
sudo apt install git-all
```

For more options, there are instructions for installing on several different Unix distributions [on the Git website](https://git-scm.com/download/linux).

## Installing Git on Windows

To install Git on Windows just go to [the Git website](https://git-scm.com/download/win) and the download will start automatically.

# Clone a Git Repository

When you downloaded Git and created a repository (assuming you know how to do this), you first need to clone that **remote repository** to be able to start coding. To clone a repository via your terminal you first need to copy the **web URL**. This you can find when you go to your repository and click on the green "Clone or download" button and then you can see the web URL. You'll need to copy that so you can use in the command for cloning a git repository.

<img src="https://user-images.githubusercontent.com/23479038/83614382-6ad81180-a585-11ea-8a99-b6451ed1d083.png" width="500px">

After you copied the web URL, you'll need to start your terminal and go to the folder you want store your project. You can go to the folder using the change directory command.

```
cd Path/To/Folder
```

When you are in the right folder you can start cloning the repository using the command for cloning a repository.

```
git clone https://github.com/GithubUser/yourProject.git
```

Congratulations you have just cloned you repository! Now you can go to the project folder using the change directory command again.

```
cd yourProject
```

# Working With Branches

- create new branch
- switch to another (existing) branch
- delete branch



# Committing Changes

# Pushing To Remote Repository

# Pulling From Remote Repository

# Fetching

# Working With Submodules