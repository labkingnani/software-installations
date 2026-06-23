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





### Save commands to a text file

```bash
nano jupyter_commands.txt
```

Paste:

```text
sudo apt update
sudo apt install python3 python3-pip -y
pip3 install notebook
jupyter notebook
```

Save with **Ctrl+O**, Enter, then **Ctrl+X**.

### Save commands as a shell script

```bash
nano install_jupyter.sh
```

Paste:

```bash
#!/bin/bash
sudo apt update
sudo apt install python3 python3-pip -y
pip3 install notebook
```

Make it executable:

```bash
chmod +x install_jupyter.sh
```

Run it later:

```bash
./install_jupyter.sh
```

### View previously used commands

Your terminal history is usually saved automatically:

```bash
history
```

Search for Jupyter-related commands:

```bash
history | grep jupyter
```

If you meant something different by "keep this commands in the terminal," tell me exactly what you want to achieve.
