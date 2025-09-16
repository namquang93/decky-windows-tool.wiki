## Install HWInfo and Rivatuner Statistics Server

This tool requires [HWInfo](https://www.hwinfo.com/) and [RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/); make sure to install them first, and set them to automatically start with the device.

## Install Decky Loader for Windows

Download and install this: https://github.com/ACCESS-DENIIED/Decky-Loader-For-Windows

### Turn of Decky Loader default startup entry

You're going to need to turn this off:

<img alt="image" src="https://github.com/user-attachments/assets/f673d896-3e4f-4598-990d-bb40e8e8d9ae" />

### Add Decky Loader auto start as Administrator

Open Task Scheduler and create a new basic task:

<img alt="image" src="https://github.com/user-attachments/assets/f33cc58c-26e2-4b12-9b2f-2f3577dbb6c3" />

You can give it any name, but for the trigger, make sure to select When I logon:

<img alt="image" src="https://github.com/user-attachments/assets/5448a5c7-aa95-4cdb-a80d-631e5723ab8b" />

For Action, choose Start a Program and select the decky loader console headless:

<img alt="image" src="https://github.com/user-attachments/assets/f79ac9c0-76d8-4527-afa7-1a56137a1444" />

Finally save it.

Now double click to it to further edit it. Make sure to enable Run with highest privilegs:

<img alt="image" src="https://github.com/user-attachments/assets/72b2015f-6603-43a9-bba5-90188d359aae" />

And make sure to disable the options that might prevent the task to run:

<img alt="image" src="https://github.com/user-attachments/assets/979049b0-b357-4008-bc59-bf636632bc51" />


<img alt="image" src="https://github.com/user-attachments/assets/b5755876-4f3b-48f0-adce-b71153c9f758" />

### Install DeckyWindowsTool plugin

To install the plugin, simply unzip the release into the `%USERPROFILE%/homebrew/plugins` (you can open this folder by pressing Windows + R and paste that path into the run)

<img width="576" height="348" alt="open_decky_plugins" src="https://github.com/user-attachments/assets/23bed4db-79c6-463d-a5e3-f12febb1a1cb" />

<img width="791" height="247" alt="extract_decky_windows_tool" src="https://github.com/user-attachments/assets/5076c116-c326-4cb3-ae40-a91f2d449b8c" />
