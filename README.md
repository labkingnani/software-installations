# software-installations
# Software Installations

## Google Chrome
Download:
https://www.google.com/chrome/

Install:
sudo apt install google-chrome-stable

## Visual Studio Code
Download:
https://code.visualstudio.com/

Install:
sudo snap install code --classic

## Network Commands

Check IP:
ip addr

Check Internet:
ping google.com

Check Network Card:
lspci

If you want to download and install **XAMPP** from the command line, the commands depend on your operating system.

### Linux (Ubuntu/Debian)
**first downlaod the XAMPP File**

<img width="664" height="65" alt="image" src="https://github.com/user-attachments/assets/4fb06982-2293-4508-877c-431417dfc20d" />

https://www.apachefriends.org/download.html

https://www.apachefriends.org/faq_linux.html

1. Download the latest installer from the official XAMPP site:

```bash
wget https://www.apachefriends.org/xampp-files/8.2.12/xampp-linux-x64-8.2.12-0-installer.run
```

2. Make it executable:

```bash
chmod +x xampp-linux-x64-8.2.12-0-installer.run
```

3. Run the installer:

```bash
sudo ./xampp-linux-x64-8.2.12-0-installer.run
```

4. Start XAMPP:

```bash
sudo /opt/lampp/lampp start
```

### Verify Latest Version

Before downloading, check the current release on:

[Apache Friends XAMPP Downloads](https://www.apachefriends.org/download.html?utm_source=chatgpt.com)



If you're on Linux, you can install **Jupyter Notebook** from the terminal using Python's package manager.

### 1. Update packages

For Ubuntu/Debian/Kali:

```bash
sudo apt update
```

### 2. Install Python and pip (if not already installed)

```bash
sudo apt install python3 python3-pip -y
```

### 3. Install Jupyter Notebook

```bash
pip3 install notebook
```

If you get a permissions error:

```bash
pip3 install --user notebook
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. If the `jupyter` command is not found

Add the local bin directory to your PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then run:

```bash
jupyter notebook
```

### Recommended (isolated installation)

Install with a virtual environment:

```bash
sudo apt install python3-venv -y
python3 -m venv jupyter-env
source jupyter-env/bin/activate
pip install notebook
jupyter notebook
```

To verify the installation:

```bash
jupyter --version
```

If you tell me your Linux distribution (Ubuntu, Debian, Kali, Fedora, Arch, etc.), I can provide the exact commands for that system.

