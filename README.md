# Robotics toolbox - TAU

Repository for the Robotics toolbox module of the Tampere University courses AUT.841 and ROBO.300. This repository uses a modified version of the official robotics toolbox for Python repository. For more information and documentation, check the official repository: https://github.com/petercorke/robotics-toolbox-python.

## Configure Docker in Windows
1. Download and install Docker Desktop: https://docs.docker.com/desktop/setup/install/windows-install/. You may need to restart your computer to finish the installation.

2. After installation, it may ask you to install or update wsl. In that case, write this command in the terminal: 

If not installed:
```
wsl --install
```

If requires update:
```
wsl --update
```
3. Download xlaunch for Windows: https://sourceforge.net/projects/vcxsrv/

4. Set up xlaunch: https://www.youtube.com/watch?v=qWuudNxFGOQ

5. Download Visual Studio Code: https://code.visualstudio.com/download

6. Download 'Docker' and 'Dev Containers' extensions in Visual Studio Code

## Configure Docker in Linux
**Install Docker:**

1. Update packages
```
sudo apt update
sudo apt upgrade -y
```

2. Install prerequisites
```
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release
```

3. Add Docker’s official GPG key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

4. Add the Docker repository
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Install Docker Engine
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

6. Enable and start Docker
```
sudo systemctl enable docker
sudo systemctl start docker
```

7. Run Docker without sudo
```
sudo usermod -aG docker $USER
newgrp docker
```

**Install Visual Studio Code:**
```
sudo apt update
sudo apt install -y wget gpg apt-transport-https software-properties-common
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /usr/share/keyrings/
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list
sudo apt update
sudo apt install -y code
```

Finally, install the **Docker** and **Dev Containers** extensions in Visual Studio Code.

## Configure Docker in macOS

This setup uses [OrbStack](https://orbstack.dev/), a lightweight alternative to Docker Desktop, and [XQuartz](https://www.xquartz.org/) to display graphical applications running inside the Docker container.

The instructions apply to both Intel and Apple Silicon (M-series) Macs.

### 1. Install OrbStack

Download and install [OrbStack](https://orbstack.dev/download).

Alternatively, if you have Homebrew installed, run:

```bash
brew install --cask orbstack
```

Open OrbStack and complete the initial setup. Make sure Docker is enabled and running.

OrbStack provides a Docker-compatible environment, so no additional Docker installation is necessary.

### 2. Install XQuartz

Download and install [XQuartz](https://www.xquartz.org/).

XQuartz provides the X11 server required to display graphical applications running inside the container.

After installation:

1. Log out of macOS and log back in (or restart your computer) to ensure XQuartz is properly registered.
2. Open XQuartz.
3. Go to **XQuartz → Settings → Security**.
4. Enable **Allow connections from network clients**.
5. Completely quit and restart XQuartz for the changes to take effect.

### 3. Install Visual Studio Code

Download and install [Visual Studio Code](https://code.visualstudio.com/download).

Alternatively, if you have Homebrew installed:

```bash
brew install --cask visual-studio-code
```

Open Visual Studio Code and install the following extensions:

- **Docker**
- **Dev Containers**


## Setup in Windows
**1. Clone the Repository**

Clone the repository in a folder:
```
git clone https://github.com/pablomalvido/rmcp_robotics_toolbox.git
```

**2. Open Visual Studio Code ...**

Then, open the folder ```rmcp_robotics_toolbox``` in Visual Studio Code. Before executing the next step, Docker Desktop must be running.

**3. Select *Dev Containers: Reopen in Container* command from the Command Palette (F1)**

The container will be built automatically, as required.

**4. Enable the use of your display:**

Follow these steps (check video from 17:48 to 18:40): https://youtu.be/qWuudNxFGOQ?si=XCha-tFMAlJTWY0P&t=1069

## Setup in Linux
**1. Clone the Repository (Linux branch)**

Clone the repository in a folder:
```
git clone https://github.com/pablomalvido/rmcp_robotics_toolbox.git
```

**2. Open Visual Studio Code ...**

Then, open the folder ```rmcp_robotics_toolbox``` in Visual Studio Code

**3. Modify devcontainer**

Open .devcontainer/devcontainer.json and make the following modifications:

Substitute these lines of code:

```
"containerEnv": {
        "DISPLAY": "host.docker.internal:0.0", //"${localEnv:DISPLAY}"
        "LIBGL_ALWAYS_INDIRECT": "1"
    },
```

by these:

```
"containerEnv": {
        "DISPLAY": "${localEnv:DISPLAY}"
    },
```

Uncomment these lines:

```
"mounts": [
    "source=/tmp/.X11-unix,target=/tmp/.X1-unix,type=bind"
],

"runArgs": [
    "--network=host"
],
```

**4. Select *Dev Containers: Reopen in Container* command from the Command Palette (F1)**

The container will be built automatically, as required.

**5. Enable the use of your display:**

Run this command on your host:

```
sudo xhost +local:docker
```

## Setup in macOS

### 1. Clone the repository

Open the macOS Terminal and clone the repository:

```bash
git clone https://github.com/pablomalvido/rmcp_robotics_toolbox.git
```

### 2. Open Visual Studio Code

Open the `rmcp_robotics_toolbox` folder in Visual Studio Code.

Make sure OrbStack is running before proceeding.

**Important:** Leave `.devcontainer/devcontainer.json` unmodified. Keep the existing Windows-style display configuration:

```json
"containerEnv": {
    "DISPLAY": "host.docker.internal:0.0",
    "LIBGL_ALWAYS_INDIRECT": "1"
},
```

OrbStack uses `host.docker.internal` to allow containers to connect to services running on the Mac. XQuartz uses this connection to display graphical applications.

### 3. Enable X11 connections and reopen the container

Before starting the development container:

1. Open XQuartz.
2. Open the macOS Terminal and run:

```bash
xhost + 127.0.0.1
```

3. Make sure OrbStack is running.
4. Open the Command Palette in Visual Studio Code (`Cmd + Shift + P`).
5. Select **Dev Containers: Reopen in Container**.

The container will be built automatically if required.

**Note:** The X11 permission command may need to be executed again whenever XQuartz is restarted.

## Test (Windows, Linux and macOS)

After installation and setup, you can test if it works. The terminal must be open in the Docker container, meaning inside the Visual Studio window. Then, you can execute the following line:

```
python3 exercises/lecture1_intro/scara_robot.py
```

If everything works fine, this should open a GUI with your robot representation and print a table in the terminal.