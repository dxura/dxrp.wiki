# Server Guide

## **How to Set Up an S&Box DXRP Community Server**

* Log Into the DXRP Website
* First, go to the DXRP website at dxrp.net and log in using your Steam account.

Screenshot 
![alt](url) 

Screenshot 
![alt](url)

## **Dashboard**
Once you are logged in, you will be taken to your **Dashboard**.
screenshot
![alt](url)

In the top-right corner, you will see your **Server Name**. 
On the top left header you will see:
**Dashboard | Servers | Players | …v | Settings**

Click the Servers tab. This will open the page showing your servers.
screenshot
![alt](url)

Next, click on your server name to open the Server Status Page

screenshot![alt](url)

## **Adding a map**
You can select your map by clicking the **Edit** and use the drop-down menu where it says **Map**. 

screenshot ![alt](url)
                 
Or Select your map Custom in the …v Drop down **Menu**

screenshot ![alt](url)

Press the Add button.
then paste in your custom map here.

screenshot ![alt](url)

## Authorization Token
Generate Your Authorization Token

On the right-hand side of the server status page, you will see a section labeled **Actions**.
Click the Refresh icon ↻  labeled **Regenerate Token**.

screenshot ![alt](url)

After the token is regenerated, click it to copy it to your clipboard.

_You will also need the following launch command:_
./sbox-server.exe +game dxura.rp +authorize TOKEN

Replace **TOKEN** with the token you copied.

## Game Directory
Open the **Game Directory**
Now navigate to your s&box installation folder.

The default location is usually:
`C:\Program Files (x86)\Steam\steamapps\common\sbox`

### _**Windows 10**_
Hold Shift + Right-click inside the folder
screenshot ![alt](url)

Click Open **PowerShell window** here

### _**Windows 11**_
**Opening the Terminal**
Right-click the folder

screenshot ![alt](url)

Click **Open in Terminal**

screenshot ![alt](url)


## Starting the Server
Once the powershell or terminal opens, 
paste the **launch command**:
```
./sbox-server.exe +game dxura.rp +authorize TOKEN
```

Replace _**TOKEN**_ with the token you copied earlier.
Press Enter and the server should begin loading.


## Creating an Auto-Restart Script
To make sure your server automatically restarts when it stops or crashes, you should create a restart loop.
### Create the Batch File
Open Notepad Paste the following code:
```
@echo off
title sbox-server - dxura.rp
color 0A

:start
echo [%date% %time%] Starting sbox-server...
echo ----------------------------------------

C:\sbox\sbox-server.exe +game dxura.rp +authorize Token

echo.
echo [%date% %time%] Server stopped or crashed.
echo Restarting in 5 seconds... (Press CTRL+C to cancel)
echo.
timeout /t 5 /nobreak
goto start
```

Save the file as:
start-server.bat
Make sure the file type is set to All Files, not .txt.
 

Edit the Server Path
You will need to change:
`C:\sbox\sbox-server.exe`
to the correct location of your **s&box server executable.
Example:
`C:\Program Files (x86)\Steam\steamapps\common\sbox\sbox-server.exe`
Also replace Token with your authorization token.


## Running the Server
Simply double-click:

screenshot ![alt](url)

start-server.bat
This will start the server and automatically restart if it stops or crashes.


Your DXRP community server should now be running.
