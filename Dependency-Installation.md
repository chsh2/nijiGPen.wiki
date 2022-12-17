# General Instruction
Python dependencies are required for most functions of NijiGPen. To install them, the most straightforward way is the dependency manager in the add-on setting of the Preferences panel.

![image](https://user-images.githubusercontent.com/110356534/208268050-2d9769c4-ef59-4597-942a-9c9aa85680da.png)

Click "Refresh" to check if packages are installed, and click "Install" button for those missing (Internet connection is required).

If the dependencies cannot be installed, there might be multiple reasons. Unfortunately, the add-on is not capable of solving all problems automatically. Please refer to the following sections for possible solutions.

# System & Blender Version Requirements
Depending on your operating system and the way Blender is installed, additional steps may be required.

## Windows
- If Blender is installed through Microsoft Store, the dependencies may not be installed properly. It is **NOT** recommended to use this add-on with Blender from Microsoft Store.
- If Blender is installed in a system folder (e.g., `C:\Program Files\Blender Foundation\`), you may need to **run Blender as administrator** to ensure the dependencies installed correctly.
    - If earlier you attempted to install dependencies without administrator permission and failed, it is recommended to remove all dependencies first (also as administrator) and then install them again.

## Mac
TODO

## Linux
TODO

# Installation Logs
During the installation process, only limited information can be shown in the Blender's main window. However, you can find more information in the Blender console or terminal, which may indicate the issues happening during the installation. For example:
 - If the installation is stuck for a long time without any output logs, there might be an Internet connection issue. Please check your network configuration, such as the VPN setting.
 - If there are messages such as "normal site-packages is not writable", the administrator permission is required. Please refer to the last section.

Such logs are available in different ways, depending on your operating system.

## Windows
The installation log is shown in the Blender console, which can be started in the menu by clicking [Window] - [Toggle System Console].

## Mac
The installation log is available only when Blender is started from a terminal. To do that, please refer to [https://docs.blender.org/manual/en/latest/advanced/command_line/launch/macos.html](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/macos.html).

## Linux
Please refer to [https://docs.blender.org/manual/en/latest/advanced/command_line/launch/linux.html](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/linux.html).

# Manual Installation
Alternatively, the dependencies can be installed by typing commands manually.

## Windows

Open either Command Prompt or PowerShell to type commands. Run them as administrator when necessary.

![image](https://user-images.githubusercontent.com/110356534/208268511-80420a5b-2d65-4521-8d57-aec2fe8a570c.png)
![image](https://user-images.githubusercontent.com/110356534/208268535-dcf2a196-1e8a-4ae2-8936-0609bab40ee8.png)

1. Enter the Python folder of Blender. The directory looks like `(Your Blender Installation Directory)\3.x\python\bin`. For example, if you installed Blender 3.3 in the default folder, then use the following command: `cd "C:\Program Files\Blender Foundation\Blender 3.3\3.3\python\bin"`.
2. Enable the `pip` module of Python: `.\python.exe -m ensurepip --upgrade`
3. Install packages: `.\python.exe -m pip install pyclipper triangle scikit-image`


## Mac
TODO

## Linux
TODO