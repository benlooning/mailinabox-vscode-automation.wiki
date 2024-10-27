## Overview

Welcome to the **mailinabox-vscode-automation** project wiki! This project contains a series of tasks that automate the management of remote servers using **Mail-in-a-Box** and **Visual Studio Code**. The goal is to minimize administrative overhead and make management as efficient as possible. In this wiki, you will find detailed guides, architectural information, troubleshooting tips, and much more to help you use the project effectively.

## Table of Contents

1. [Introduction and Project Overview](#introduction-and-project-overview)
2. [Setup and Installation Guides](#setup-and-installation-guides)
3. [Detailed Task Descriptions](#detailed-task-descriptions)
4. [Advanced Usage and Customization](#advanced-usage-and-customization)
5. [Troubleshooting](#troubleshooting)
6. [Best Practices](#best-practices)
7. [FAQs](#faqs)
8. [Project Architecture and Diagrams](#project-architecture-and-diagrams)
9. [Contributing Guide](#contributing-guide)

## Introduction and Project Overview

The **mailinabox-vscode-automation** project provides a collection of **VS Code tasks** that can be used to manage and automate routine tasks on remote servers. The main tasks include:

- Initializing an SSH agent for secure connections.
- Updating and maintaining servers.
- Managing and updating **Mail-in-a-Box** instances.
- Synchronizing backups to maintain an up-to-date local copy of server data.

## Setup and Installation Guides

To use this project effectively, follow these steps:

### 1. Prerequisites

- **Visual Studio Code**: VS Code is the recommended IDE for executing the tasks.
- **VS Code Extensions**:
  - **Remote - SSH** (`ms-vscode-remote.remote-ssh`): Allows connecting to remote servers directly from VS Code.
  - **GitHub Pull Requests and Issues**: Helps you sign in to GitHub and manage pull requests and issues.

### 2. Setting up SSH Configuration

Add SSH configuration to your system to easily connect to your servers:

```ssh
Host my-server
    HostName 192.168.1.100
    User root
    IdentityFile ~/.ssh/id_rsa_box
```

### 3. Clone the Repository

```bash
git clone <repository-url>
```

### 4. Create Server Configuration File

Create a file named `server_config.env` in the project directory. This file stores sensitive data, such as the path to the SSH key and the username:

```env
SSH_KEY_PATH=~/.ssh/id_rsa_box
SSH_USER=root
```

Make sure this file is not added to the Git repository by configuring `.gitignore` accordingly.

### 5. `.gitignore` Configuration

Configure the `.gitignore` file to prevent sensitive files from being versioned:

```gitignore
# Ignore everything in the .vscode folder
.vscode/*

# Except tasks.json
!.vscode/tasks.json

# Sensitive information
*.env
.ssh/
backups/
```

## Detailed Task Descriptions

### 1. Init SSH Agent

- **Description**: This task starts the SSH agent if it is not already running and adds the SSH key if it is not already loaded. This is necessary to establish a secure connection to the remote server.
- **When to Run**: This task is automatically executed before any other tasks that require an SSH connection.

### 2. Update & Upgrade Remote Server

- **Description**: Updates and upgrades the remote server by running `apt-get update && apt-get upgrade`.
- **Dependencies**: Depends on the `Init SSH Agent` task to ensure the connection can be established.
- **Inputs**: Requires the server IP or hostname as input.

### 3. Update Mail-in-a-Box

- **Description**: Runs the Mail-in-a-Box setup script on the remote server to apply updates and configuration changes.
- **Dependencies**: This task also depends on the `Init SSH Agent` task.

### 4. Reboot Remote Server

- **Description**: Reboots the remote server to apply the changes made.
- **Dependencies**: `Init SSH Agent` must be executed before rebooting the server.

### 5. Sync Mail-in-a-Box Backup

- **Description**: Synchronizes the Mail-in-a-Box backup directory from the remote server to the local project directory. A separate backup directory is created for each server.
- **Dependencies**: Depends on `Init SSH Agent`.
- **Details**: The backup is stored under `backups/mailinabox/{server-ip}`. The local backup is updated to match exactly what is on the server.

## Advanced Usage and Customization

The project provides flexibility for integrating your own automation scripts and expanding the existing tasks:

- **Create Custom Tasks**: New tasks can be added in `tasks.json` to meet specific requirements.
- **Custom Adjustments**: Modify the existing tasks to better support certain servers or environments (e.g., other Linux distributions or additional maintenance tasks).

## Troubleshooting

### 1. SSH Connection Issues
- Ensure the SSH key is added to the agent using `ssh-add ~/.ssh/id_rsa_box`.
- Check the permissions of the SSH key (`chmod 600 ~/.ssh/id_rsa_box`).

### 2. Permission Denied Errors
- Make sure the user on the remote server has the appropriate permissions to execute the commands.

### 3. Rsync Failures
- Verify that the remote server is reachable and that the backup directory (`/home/user-data/backup`) exists.

## Best Practices

- **SSH Key Management**: Use the SSH agent to securely keep the key in memory and avoid entering the passphrase repeatedly.
- **Protect Sensitive Data**: Ensure that `.env` files, SSH keys, and other sensitive information are not included in the Git repository.
- **Regular Backups**: Use the `Sync Mail-in-a-Box Backup` task regularly to keep current backups available locally.

## FAQs

### Why is `tasks.json` not being added to the Git repository?
Make sure `.gitignore` is configured so that only `.vscode/tasks.json` is included in the repository, while the rest of the `.vscode` folder is ignored.

### How do I add a new server?
Add the server details to the `~/.ssh/config` file and then run the desired tasks through VS Code to manage the new server.

## Project Architecture and Diagrams

### Architecture Overview

The project uses **Visual Studio Code** as the central IDE for managing **remote servers**. The **SSH connection** is managed by the Remote SSH agent, and all automation tasks are configured in `tasks.json` for easy reuse. Backups are synchronized locally using `rsync` to maintain an up-to-date copy of server data.

- **SSH Connections**: Uses an SSH agent for secure authentication.
- **Automation Tasks**: Defined in `tasks.json` for easy reuse.
- **Mail-in-a-Box Management**: Automated updates and backups.

## Contributing Guide

### How to Contribute
- **Bug Reports**: Open an issue to report bugs or make suggestions.
- **Pull Requests**: Submit improvements or new features as a pull request. Ensure your code is tested and follows the guidelines.
- **Discussions**: Use GitHub Discussions to discuss ideas or questions about the project.

### Development Guidelines
- Ensure the code is clean, documented, and well-structured.
- Carefully review changes for potential security issues, especially when managing sensitive data.

The goal of this wiki is to provide all the information and assistance you need to use and develop the project successfully. If you still have questions, don't hesitate to ask in the community or open an issue.

