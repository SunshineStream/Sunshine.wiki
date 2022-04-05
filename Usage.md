## Usage
- See [setup](#setup) section for your specific OS
- run `sunshine <directory of conf file>/sunshine.conf`  
ℹ️  The configuration file specified will be created if it doesn't exist
- If running for the first time, make sure to note the username and password Sunshine showed to you, since you **cannot get back later**!
- Setup applications in the web ui  
ℹ️ `assets/apps_<os>.json` is an [example](#application-list) of a list of applications that are started just before running a stream  
❗ Application list is not fully supported on MacOS
- In Moonlight: Add PC manually
- When Moonlight request you insert the correct pin on sunshine:
 - Type in the URL bar of your browser: `https://xxx.xxx.xxx.xxx:47990` where `xxx.xxx.xxx.xxx` is the IP address of your computer
 - Ignore any warning given by your browser about "insecure website"
 - You should compile the next page with a new username and a password, needed to login into the next step
 - Press "Save" and log in using the credentials given above 
 - Go to "PIN" in the Header
 - Type in your PIN and press Enter, you should get a Success Message
- Click on one of the Applications listed
- Have fun :)

## Setup
### Linux
ℹ️ sunshine needs access to uinput to create mouse and gamepad events:

- Add user to group 'input':
  ```bash
  usermod -a -G input $USER
  ```
- Create udev rules:
 - Run the following command: 
   ```bash
   nano /etc/udev/rules.d/85-sunshine-input.rules
   ```
 - Input the following contents:  
   `KERNEL=="uinput", GROUP="input", MODE="0660"`
 - Save the file and exit
   1. `CTRL+X` to start exit
   2. `Y` to save modifications
- `assets/sunshine.conf` is an example configuration file. Modify it as you see fit, then use it by running:  
  ```bash
  sunshine <path to conf>/sunshine.conf
  ```
- Configure autostart service  
  `<build directory>/sunshine.service` is used to start sunshine in the background. To use it, do the following:
 1. Copy it to the users systemd  
    ```bash
    cp sunshine.service ~/.config/systemd/user/
    ```
 2. Starting
  - Onetime: 
    ```bash
    systemctl --user start sunshine
    ```
  - Always on boot:
    ```bash
    systemctl --user enable sunshine
    ```

#### Additional Setup for KMS:
Please note that `cap_sys_admin` may as well be root, except you don't need to be root to run it.
It's necessary to allow Sunshine to use KMS
```bash
sudo setcap cap_sys_admin+p sunshine
```


#### Troubleshooting
- If you get "Could not create Sunshine Gamepad: Permission Denied", ensure you are part of the group "input":
  ```bash
  groups $USER
  ```
	
- If Sunshine sends audio from the microphone instead of the speaker, try the following steps:
	1. Check whether you're using Pulseaudio or Pipewire
		- Pulseaudio:
                  ```bash
                  pacmd list-sources | grep "name:"
                  ```
		- Pipewire:  
                  ```bash
                  pactl info | grep Source
                  ```
                  In some causes you'd need to use the `sink` device. Try `pactl info | grep Sink`, if _Source_ doesn't work. If neither work, try `pactl list short sources` and use trial and error on each device.
	2. Copy the name to the configuration option "audio_sink"
	3. Restart sunshine

- If you get "Error: Failed to create client: Daemon not running", ensure that your avahi-daemon is running:
```bash
systemctl status avahi-daemon
```

- If you use hardware acceleration on Linux using an Intel or an AMD GPU (with VAAPI), you will get tons of [graphical issues](https://github.com/loki-47-6F-64/sunshine/issues/228) if your ffmpeg version is < 4.3. If it is not available in your distribution's repositories, consider using a newer version of your distribution.
	- Ubuntu started to ship ffmpeg 4.3 starting with groovy (20.10). If you're using an older version, you could use [this PPA](https://launchpad.net/%7Esavoury1/+archive/ubuntu/ffmpeg4) instead of upgrading. **Using PPAs is dangerous and may break your system. Use it at your own risk.**


### MacOS
- Sunshine can only access microphones on macOS due to system limitations. To stream system audio use [Soundflower](https://github.com/mattingalls/Soundflower) or [BlackHole](https://github.com/ExistentialAudio/BlackHole) and select their sink as audio device in `sunshine.conf`

#### Usage & Limitations:
- Command Keys are not forwarded by Moonlight. Right Option-Key is mapped to CMD-Key.
- Gamepads are not supported

### Windows
- For gamepad support install [ViGEmBus](https://github.com/ViGEm/ViGEmBus/releases)

## Shortcuts
All shortcuts start with CTRL + ALT + SHIFT, just like Moonlight
- CTRL + ALT + SHIFT + N --> Hide/Unhide the cursor (This may be usefull for Remote Desktop Mode for Moonlight)
- CTRL + ALT + SHIFT + F1/F13 --> Switch to different monitor for Streaming

## Application List
ℹ️ You can change the Application List in the "Apps" section of the User Interface `https://xxx.xxx.xxx.xxx:47990/`  
❗ Application List is not fully support on MacOS
- You can use Environment variables in place of values
 - $(HOME) will be replaced by the value of $HOME
 - $$ will be replaced by $ --> $$(HOME) will be replaced by $(HOME)
- env: Adds or overwrites Environment variables for the commands/applications run by Sunshine.
 - "Variable name":"Variable value"
- apps: The list of applications
 - Example:
	```json
	{
	"name":"An App",
	"cmd":"command to open app",
	"prep-cmd":[
			{
				"do":"some-command",
				"undo":"undo-that-command"
			}
		],
	"detached":[
		"some-command",
		"another-command"
		]
	}
	```
	- name: Self explanatory
	- output <optional>: The file where the output of the command is stored
		- If it is not specified, the output is ignored
	- detached: A list of commands to be run and forgotten about
	- prep-cmd: A list of commands to be run before/after the application
		- If any of the prep-commands fail, starting the application is aborted
		- do: Run before the application
			- If it fails, all 'undo' commands of the previously succeeded 'do' commands are run
		- undo <optional>: Run after the application has terminated
			- This should not fail considering it is supposed to undo the 'do' commands.
			- If it fails, Sunshine is terminated
	- cmd <optional>: The main application
		- If not specified, a processs is started that sleeps indefinitely

1. When an application is started, if there is an application already running, it will be terminated.
2. When the application has been shutdown, the stream shuts down as well.
3. In addition to the apps listed, one app "Desktop" is hardcoded into Sunshine. It does not start an application, instead it simply starts a stream.

Linux
```json
{
	"env":{ 
		"DISPLAY":":0",
		"DRI_PRIME":"1",
		"XAUTHORITY":"$(HOME)/.Xauthority",
		"PATH":"$(PATH):$(HOME)/.local/bin"
	},
	"apps":[
	{
		"name":"Low Res Desktop",
		"prep-cmd":[
		{ "do":"xrandr --output HDMI-1 --mode 1920x1080", "undo":"xrandr --output HDMI-1 --mode 1920x1200" }
		]
	},
	{
		"name":"Steam BigPicture",

		"output":"steam.txt",
		"cmd":"steam -bigpicture",
		"prep-cmd":[]
	}
	]
}
```
Windows
```json
{
	"env":{
		"PATH":"$(PATH);C:\\Program Files (x86)\\Steam"
	},
	"apps":[
	{
		"name":"Steam BigPicture",

		"output":"steam.txt",
		"prep-cmd":[
			{"do":"steam \"steam://open/bigpicture\""}
		]
	}
	]
}
```
