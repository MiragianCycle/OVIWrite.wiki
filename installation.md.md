# Installation Steps

## MacOS/Linux

1. **Open Terminal:** Launch the terminal emulator on your MacOS or Linux system.

2. **Package Manager Installation:**
   - For MacOS: Install Homebrew by running the command:
     ```shell
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```
   - For Linux: Use your system's package manager or follow specific instructions provided by your distribution.

## Linux Package Manager Installation

For different Linux distributions, use the respective package managers to install required dependencies.

### Debian-based (e.g., Ubuntu)

**Update Package Lists:**
   - Open the terminal and update the package lists:
     ```shell
     sudo apt update
     ```

**Install Dependencies:**
   - Install necessary packages using apt:
     ```shell
     sudo apt install nodejs python3 neovim git fzf ripgrep pandoc npm wget
     sudo pip3 install neovim-remote
     pip3 install --user pynvim
     ```
**Additional steps may include installing LaTeX for document processing:
     ```shell
     sudo apt install texlive-full # For LaTeX support
     ```

### Arch-based (e.g., Arch Linux)

**Update Package Lists:**
   - Open a terminal and update the package lists:
     ```shell
     sudo pacman -Syu
     ```

**Install Dependencies:**
   - Use pacman to install necessary packages:
     ```shell
     sudo pacman -S nodejs python neovim git fzf ripgrep pandoc npm wget
     sudo pip3 install neovim-remote
     pip3 install --user pynvim
     ```
   - Additional steps may include installing LaTeX for document processing:
     ```shell
     sudo pacman -S texlive-most # For LaTeX support
     ```

### Fedora-based (e.g., Fedora)

**Update Package Lists:**
   - Open a terminal and update the package lists:
     ```shell
     sudo dnf update
     ```

**Install Dependencies:**
   - Use dnf to install necessary packages:
     ```shell
     sudo dnf install nodejs python3 neovim git fzf ripgrep pandoc npm wget
     sudo pip3 install neovim-remote
     pip3 install --user pynvim
     ```
   - Additional steps may include installing LaTeX for document processing:
     ```shell
     sudo dnf install texlive-scheme-full # For LaTeX support
     ```

Please note that the package names might slightly differ depending on the specific distributions or repository configurations. Adjust the commands accordingly based on the package names available in the respective package managers.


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
