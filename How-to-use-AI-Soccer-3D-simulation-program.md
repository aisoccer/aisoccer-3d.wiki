AI Soccer 3D simulation runs on Webots Robot Simulator in Windows (8.1 and 10) and Linux (>16.04) operating systems. 

Please follow the next steps to download and use the AI Soccer 3D simulation environment for AI World Cup 2020 development.

**Important**: If you use Windows and don't have a Python environment and Webots installed you can use the installer package in the [releases](https://github.com/aisoccer/aisoccer-3d/releases) page to install and set all the required software automatically. *(remember to choose the option ADD TO PATH while in the installing Miniconda step)*

### **0. Install Python and the required libraries**

A Python 3 environment is necessary to run the AI Soccer 3D environment.

Download Python 3.7 via:

1. [Python Official Website](https://www.python.org/downloads/)
2. [Anaconda Environment](https://www.anaconda.com/)

**Obs:** Installing Python with Anaconda installs necessary packages to run the 'examples' provided in the AI Soccer 3D environment. If not, the necessary libraries should be installed using the 'pip' package manager.

Required Libraries: **h5py, numpy==1.16.0, tensorflow, torch==1.5.0, torchvision==0.6.0, matplotlib**

### **1. Install Webots Robot Simulator**

Please refer to Webots official website's [installation procedure](https://www.cyberbotics.com/doc/guide/installation-procedure). **AI Soccer 3D uses Webots R2020a revision 1.**

- By default configuration, Webots simulator is set to run the simulation as soon as the world is loaded. Since the configuration file ('config.json') is only read at the beginning of the simulation, it is advised to set the default start mode as 'Pause'. Go to Tools->Preferences->General and set 'Startup mode' to 'Pause'.

### **2. Download AI Soccer 3d simulator**

Download the current version of the simulator in the [releases](https://github.com/aisoccer/aisoccer-3d/releases) page.

Before running the AI Soccer 3D simulator, the PYTHONPATH environment variable should be set:

1. Windows: Set PYTHONPATH in the system environment variables to "C:\Program Files\Webots/lib/controller/python3X"
2. Linux: Set PYTHONPATH in the system environment variables to "/usr/local/webots/lib/controller/python3X"

For example, if you use Python 3.7 in Windows you should set the PYTHON PATH in your environment variables to: "C:\Program Files\Webots/lib/controller/python37".

For example, if you use Python 3.7 in Linux you can run the following command in the terminal before opening webots: "export PYTHONPATH=/usr/local/webots/lib/controller/python37".

### **3. Run AI Soccer 3D simulation in Webots**

There are 2 types of robots in the AI Soccer 3d simulator. You can choose which robot to use by choosing two types of world files: "aisoccer_1.wbt" and "aisoccer_2.wbt".

**AI WORLD CUP 2020 uses the "aisoccer_2.wbt" world. Therefore, focus your development to this enviroment.**

Open 'aiwc_soccer2.wbt' in 'worlds' directory of AI Soccer 3D simulation. When you 'run' (Ctrl + 2) the simulation, the Referee program begins a game by calling two AI Soccer sample programs as the team AIs.

- The current version of the simulator need a license. Please contact the AI World Cup 2020 administrators to get a license.

- For a faster simulation, you can lower the quality of the main view. Go to Tools->Preferences->OpenGL and set 'Main 3D view anti-aliasing' to 'off' and check 'Disable shadows' and 'Disable shaders' boxes.

### **4. Modify configuration file 'config.json'**

'config.json' file in the root directory of 'aisoccer-3d' simulation sets some game options and set players. **"executable" and "datapath" paths are the relative paths from the root directory of 'aisoccer-3d' simulation.**

Fields in "rule" specify the game options (in the official matches, default values will be used):
1. "game_time": the game duration in seconds (default: 300).
2. "deadlock": if set to false, 'Deadlock' rules in [Game Rules](https://github.com/aiwc/test_world/wiki/Game-Rules) are ignored (default: true).

Fields in "team_a" and "team_b" specify the AI Soccer players' information:
1. "name": the team's name
2. "executable": the team AI executable path **(this must be specified correctly on both teams to run the simulation)**
3. "datapath": the path where AI can output some files
4. "keyboard": control the robots using the keyboard

Fields in "commentator" specify the AI Commentator program's information:
1. "name": the team's name
2. "executable": the team AI executable path **(this must be specified correctly on both teams to run the simulation)**
3. "datapath": the path where AI can output some files
4. "keyboard": control the robots using the keyboard

Fields in "reporter" specify the AI Reporter program's information:
1. "name": the team's name
2. "executable": the team AI executable path **(this must be specified correctly on both teams to run the simulation)**
3. "datapath": the path where AI can output some files

Fields in "tool" specify the extra settings:
1. "repeat": if set to true, the same game with same opponent is repeated after a game ends. **When set to true, 'EPISODE_END' is sent instead of 'GAME_END' as the 'reset_reason'** (default: false).
2. "multi_view": set different camera views during the game for enhanced entertainment.
3. "record": if set to true, the game is recorded and saved at "record_path" when the game ends. This setting cannot be used with "repeat" option. **If "repeat" is set to true, "record" will internally be forced to be false** (default: false). **After the game is finished, recording takes several minutes to save the video. You need to wait until 'INFO: Video creation finished.' is shown in the Webots Console (Ctrl + L).**
4. "record_path": the path in the PC where the recorded video will be stored (default: ""). **This is the path where the video is to be saved and not the filename of the video.** The filename of the video is automatically set as '[{timestamp}]{team_a_name}_{team_b_name}.mp4'.  **With the default empty string, the simulator will attempt to save the video in the root directory '/'. You must specify an adequate path for the video to be stored.**
5. "replay": set replay function after scoring situations.
6. "patch_visible": If true, show the robot patch to help the gamer to identify robots.
7. "show_comments": If true, the comments from the commentator are displayed on the screen and not only spoken by the text-to-speech system.

Fields in "license" specify your license information:
1. "email": the e-mail registered by your team to receive the key from the AIWC 2020 administrator.
2. "signature": the key you received by email from the AIWC 2020 administrator.

### **5. (Optional) Install Python numerical computation and deep learning libraries**

If you wish to run the deep learning examples, python numerical computation libraries, such as numpy, and deep learning libraries should be installed. 

The deep learning sample codes are implemented using [PyTorch library](https://pytorch.org/).

The AI Soccer 3D simulator is also compatible with [Tensorflow library](https://www.tensorflow.org/). The *tensorflow* version to be used in AIWC 2020 will be defined soon.