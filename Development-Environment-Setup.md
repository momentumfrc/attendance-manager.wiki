# Development Environment Setup

## Prerequisites
1. Installation of [Visual Studio Code](https://code.visualstudio.com/)
1. Installation of [git](https://git-scm.com/)

## Docker

### Why use Docker?
Docker is a system for creating and managing "containers." These containers are similar to virtual machines in that they allow the installation of software and development tools in a manner that is consistent across different machines and does not conflict with other installed software. We use docker to provide a standard development environment so developers don't have to worry about managing individual software tools that could vary from one system to another. For more information, refer to the [Docker website](https://www.docker.com/resources/what-container).

### Why do I need WSL 2?
Docker fundamentally uses Linux-specific kernel features. As such, Docker will only run on Linux devices. To use Docker on a Windows computer, it needs to be installed in a Linux virtual machine. Traditionally, this was accomplished using Windows Hyper-V or Virtualbox; however Hyper-V is only available in professional editions of Windows 10 and Virtualbox is not as efficient (Hyper-V is a [type 1 hypervisor](https://en.wikipedia.org/wiki/Hypervisor#Classification) while Virtualbox is a [type 2 hypervisor](https://en.wikipedia.org/wiki/Hypervisor#Classification)). Luckily, Microsoft recently released the new version of the Windows Subsystem for Linux which includes a lightweight Linux-based virtual machine. Once this is installed and enabled, Docker will use it to run.

### How to install Docker?
1. Install the Windows Subsystem for Linux v.2 (WSL 2). The [official Microsoft instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10) are a good resource, and they have been summarized below.
   1. Verify your Windows installation is recent enough \
      Open the Run menu (**Windows logo key** + **R**), type **winver**, and push **OK**.
      Where it says **OS Build ####** ensure that **####** is greater than or equal to 19041.
      If your Windows is out of date, update to the latest Windows version.
   1. Install the Windows Subsystem for Linux \
      Open PowerShell as an administrator by right-clicking the Start Menu and choosing "Windows Powershell (Admin)." Enter the following command:
      ```
      dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
      ```
   1. Enable the 'Virtual Machine Platform' optional component \
      In an administrator PowerShell window, enter the following command:
      ```
      dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
      ```
   1. Restart your machine.
   1. Set WSL 2 as your default version \
      In an administrator PowerShell window, enter the following command:
      ```
      wsl --set-default-version 2
      ```
      You may see an error message which says `WSL 2 requires an update to its kernel component. For information please visit https://aka.ms/wsl2kernel`.
      If this occurs, follow that link ([https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel)) and follow those instructions.
      **Once you have installed the kernel update, be sure to run the above command again.**
1. Install Docker Desktop. The [official Docker instructions](https://docs.docker.com/docker-for-windows/install-windows-home/) are a good resource, and they have been summarized below.
   1. Download Docker Desktop from the [Docker Website](https://www.docker.com/get-started). Run the installer once it has been downloaded.  
   1. When prompted, ensure the Enable WSL 2 Features option is selected on the Configuration page.
   1. Follow the prompts to complete the installation of Docker desktop.

## Visual Studio Code
1. Install the [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension
2. Clone this repository and open it in Visual Studio Code
3. Open the VSCode command prompt (F1) and enter the command `Remote-Containers: Reopen in Container`
4. Wait for the containers to be built (this could take a while).
