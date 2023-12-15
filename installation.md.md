# Installation Steps

## MacOS/Linux

1. **Open Terminal:** Launch the terminal emulator on your MacOS or Linux system.

2. **Package Manager Installation:**
   - For MacOS: Install Homebrew by running the command:
     ```shell
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```
   - For Linux: Use your system's package manager or follow specific instructions provided by your distribution.

3. **Install Dependencies:**
   - Update Homebrew (MacOS) or the package manager (Linux) using:
     ```shell
     brew update # For MacOS
     sudo apt update # For Debian/Ubuntu-based Linux
     ```
   - Install required packages:
     ```shell
     brew install node python nvim git fzf ripgrep pandoc npm wget
     sudo pip3 install neovim-remote
     pip3 install --user pynvim
     ```
   - Additional steps may include installing LaTeX for document processing.

4. **Configuration Check:**
   - Reboot your machine and open NeoVim.
   - Type `:` to enter command mode and execute `checkhealth` to verify the setup.

## Windows

1. **Package Manager for Windows:**
   - Install a package manager suitable for Windows, such as Chocolatey or scoop.
   - Detailed instructions for package manager installation on Windows will be provided soon.

2. **Download Required Software:**
   - Once the package manager is set up, download and install necessary dependencies (NeoVim, Git, Python, etc.).

3. **Configuration Check:**
   - Reboot your machine and launch NeoVim.
   - Execute `checkhealth` within NeoVim to ensure the setup is complete.

## Android

1. **Install Termux:** 
   - Access the Google Play Store and download Termux, a terminal emulator for Android.

2. **Terminal Setup:**
   - Open Termux and follow any initial setup instructions provided.
   - Use Termux's package manager to install required dependencies, such as NeoVim, Git, and others.

3. **Configuration Check:**
   - Launch NeoVim within Termux and perform necessary configuration checks to ensure proper setup.
