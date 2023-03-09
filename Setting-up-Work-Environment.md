# Visual Code and SSH remote Access

Created: March 8, 2023 6:25 PM
Creator: JP Sainfeld

![Visual Studio Code ](./visual-studio-code.png)

Visual Studio Code 

# Overview

To develop and write programs on Raspberry Pi or (other single board computers), it is convenient to be able to edit, debug, and run the target code directly from your laptop or personal computer, without having to connect a mouse/keyboard and monitor to your Pi. 

Of course one quite popular approach is to use SSH but it has several shortcomings: 
1. to move files back and forth you have to use scp (secure copy) which can slow down the workflow 
2. You are limited to using vi/vim, nano, emacs for writing/editing your code 
3. You don't get the full advantage of a debugger 

This tutorial specifically focuses on the Raspberry Pi 4 (Raspbian OS, 32 and 64-bit) and explains how you can achieve set up your work environment by using Visual Studio Code and a plug-in called Remote -SSH. With this setup, you do not need to connect a separate mouse and keyboard to your Raspberry Pi, and you can use your laptop (Mac/Windows/Linux) to write, edit, debug, and run your programs on Raspberry Pi.

We found this workflow so convenient at Ubo that we ended up adopting it as our main way of coding and running our code on Ubo Pods. 

After a brief introduction on VS code and its plug-in for Remote SSH, we will see the details of installation specific to these platforms. 

We will also show you how to verify that the installation is working properly on Raspberry Pi 4 or Linux.

# Introduction

## Visual Studio Code

Visual Studio Code (VS Code) is a free, open-source code editor developed by Microsoft.

 It has quickly become one of the most popular code editors in the developer community due to its ease of use, powerful features, and extensive customization options.

This tutorial will provide an overview of Visual Studio Code and its features, as well as step-by-step instructions on how to use it effectively for web development, Python, and other programming languages. 

We will cover everything from installation to advanced features such as debugging, testing, and version control.

## Remote -SSH

The Remote SSH plug-in provided in Visual Studio Code allows you to work with a remote machine or device as if it were your local machine. 

This means that you can edit, debug, and run code on a remote machine or device using the same interface and tools that you would use on your local machine.

The plug-in works by establishing a secure SSH connection between your local machine and the remote machine or device. 

Once the connection is established, you can access the remote file system, execute remote commands, and even use the remote machine's terminal directly from within Visual Studio Code.

This functionality is particularly useful for developers who work with embedded systems, as it allows them to develop and debug code directly on the target hardware without the need for additional hardware or software.

To use the Remote SSH plug-in, you will need to have SSH access to the remote machine or device. 

You will also need to install the plug-in in Visual Studio Code and configure it to connect to the remote machine or device.

Once the plug-in is installed and configured, you can open the remote file system, edit files, run and debug code, and access the remote terminal directly from within Visual Studio Code. 

This makes it much easier to develop and debug code for embedded systems, as you can do everything from within a single, integrated development environment.

# Installing Visual Studio Code

## Method #1

Here's a step-by-step guide on how to install Visual Studio Code on a Raspberry Pi 4.

- First, make sure that your Raspberry Pi 4 is up-to-date by running the following commands in the terminal:

```

***sudo apt update
sudo apt upgrade***
```

- Next, download the Visual Studio Code package for ARM processors from the official website. You can do this using the following command:

```

***wget https://code.visualstudio.com/sha/download?build=stable&os=linux-armhf***
```

- Once the download is complete, extract the package using the following command:

```

***tar zxvf ./download\?build\=stable\&os\=linux-armhf***
```

Note: The name of the downloaded package may vary depending on the version and build number.

- Move the extracted folder to your desired location using the following command:

```

***sudo mv ./VSCode-linux-armhf /usr/share/code***

```

- Create a symbolic link for the Visual Studio Code executable using the following command:

```

***sudo ln -s /usr/share/code/bin/code /usr/bin/code***
```

- Launch Visual Studio Code using the following command:/

```
***code***
```

Congratulations! You have successfully installed Visual Studio Code on your Raspberry Pi 4.

If you encounter any issues during the installation process, please refer to the official Visual Studio Code documentation for additional troubleshooting tips.

## Method # 2

There exists an alternate way to do so with ***apt-get***.

[data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%2730%27%20height=%2730%27/%3e](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%2730%27%20height=%2730%27/%3e)

You can also install Visual Studio Code on Raspberry Pi 4 using the apt-get package manager. Here are the steps:

- Open the terminal on your Raspberry Pi 4 and run the following command to update the package list:

```
***sudo apt-get update***
```

- Install Visual Studio Code by running the following command:

```
***sudo apt-get install code***
```

1. Wait for the installation to complete. This may take a few minutes.
2. Once the installation is complete, you can launch Visual Studio Code from the terminal by running the following command:

```
***code***
```

Congratulations! You have successfully installed Visual Studio Code on your Raspberry Pi 4 using apt-get.

## Notes:

This method will install the open-source version of Visual Studio Code, which does not include some of the proprietary features, such as support for some programming languages and extensions. 

If you need these features, you may want to consider installing Visual Studio Code using the method #1.

## Install Remote SSH extension

[data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%2730%27%20height=%2730%27/%3e](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%2730%27%20height=%2730%27/%3e)

how to install and use the Remote SSH extension on Visual Studio Code to connect to a target device such as a Raspberry Pi 4:

1. Open Visual Studio Code on your development host machine.

2. Install the Remote SSH extension by clicking on the Extensions icon on the left-hand side menu, searching for "Remote SSH" in the search bar, and clicking on "Install" for the extension by Microsoft.
3. Once the extension is installed, click on the "Remote Explorer" icon in the left-hand side menu, then click on the gear icon at the top of the Remote Explorer panel and select "Add SSH Host..." from the dropdown menu.
4. In the "Add Remote Connection" dialog that appears, enter the hostname or IP address of your target device (e.g. Raspberry Pi 4), and select "SSH" as the connection type. If you have set up SSH key-based authentication, select "Open Config File" and enter the path to your SSH config file. Otherwise, enter your username and password for the target device.
5. Once you've entered the necessary information, click "Connect" to establish the SSH connection. You should see the target device appear in the Remote Explorer panel.
6. To open a folder on the target device, right-click on the device in the Remote Explorer panel and select "Connect to Host...", then select the folder you want to open.
7. Once you've opened a folder on the target device, you can edit files and folders as you would on your development host machine. Any changes you make will be reflected on the target device.
8. To disconnect from the target device, right-click on the device in the Remote Explorer panel and select "Disconnect from Host".

That's it! You can now use the Remote SSH extension on Visual Studio Code to develop on your target device remotely. This can be useful for debugging, testing, and deploying code on devices with limited resources, such as the Raspberry Pi 4.

# References

## Bibliographical References:

- Visual Studio Code. (2021). Retrieved from **[https://code.visualstudio.com/](https://code.visualstudio.com/)**
This is the official website for Visual Studio Code, maintained by Microsoft. It provides detailed documentation, tutorials, and resources for using VS Code.
- Brown, B. (2020). Visual Studio Code: The Ultimate Guide. Packt Publishing Ltd.
This book provides a comprehensive guide to using Visual Studio Code, including installation, customization, and advanced features. It is a great resource for both beginners and experienced developers.
- Thomsen, F. (2021). Visual Studio Code: A Complete Guide for Beginners. Skillshare.
This online course is designed for beginners who want to learn how to use Visual Studio Code for web development. It covers basic features such as code editing and debugging, as well as more advanced topics such as extensions and plugins.