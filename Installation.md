## Installation

You can install the beta channel at: https://my.roku.com/account/add/NR9GXRQ (limited to 20 installs and expires May 2, 2025)


## Side Loading
If the link is not loading or you otherwise want to sideload this you can do so by doing the following (this is not a full tutorial, I may make one at some point). There may be a better way to do this, but this was what I was able to figure out without any previous instruction/documentation.

## How to Enable Developer Mode on Roku

To enable developer mode on your Roku device, follow these steps:

1. **Turn on your Roku device** and navigate to the home screen.
2. **Press the following sequence of buttons on your Roku remote**:
   - Home button three times
   - Up button twice
   - Right button once
   - Left button once
   - Right button once
   - Left button once
   - Right button once

3. **Note down the IP address and username** displayed on the screen.
4. **Select "Enable installer and restart"** and press "OK" on your remote.
5. **Read and accept the Developer Tools License Agreement**.
6. **Create a development web server password** and confirm.
7. **Wait for your Roku device to reboot**. Once it restarts, developer mode is enabled.

### Next Steps

After enabling developer mode, you can use the Development Application Installer via your web browser to sideload apps.

Would you like more details on how to sideload apps or any other assistance?


Easy: 

- Download the ZIP here: https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases/download/v1.6/Stitch.Revitalized1-5-0003.zip
- Upload the ZIP file

Manual Compiling:

- Download this repo
- Install Visual Studio Code
- Install the required extensions/software: BrightScript Function Comment, BrightScript Language, nodejs, and anything else it requires; it should prompt you
- Modify the bsconfig.json by entering your Rokus IP address and the password you set (you can also access the Roku through telnet or web browser once this is enabled (it will also create a folder called "out" where it will place a .zip)
- Click on Run > Start Debugging and it will install the app on your device
- You may need to run a 'npm install' command in the terminal of Visual Studio Code