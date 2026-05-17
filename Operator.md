

## **How to Set Up an S&Box DXRP Community Server**
***


## #1. **Log Into the DXRP Website**

* First, go to [dxrp.net](dxrp.net) and login.



***
![alt](https://i.imgur.com/JDZazXG.png)
***

*  Log in using your Steam account at the top right.


***
![alt](https://i.imgur.com/8jlFWz6.png) 






##  #2. **Dashboard**

*  Once you are logged in, you will be taken to your **Dashboard**.

***
![alt](https://i.imgur.com/QvcemWv.png)
***

*  In the top-right corner, you will see your **Server Name**. 

*  On the top left header you will see:
**Dashboard | Servers | Players | …v | Settings**

*  Click the Servers tab. This will open the page showing your servers.

***
![alt](https://i.imgur.com/Vs4uaKj.png)
***

*  Next, click on your server name.

***
![alt](https://i.imgur.com/GPrMR8E.png)
***

*  This will open the Server Status Page.

***
![alt](https://i.imgur.com/HWEB6l9.png)





## #3. **Adding a map**

* You can select your map by clicking the **Edit** and use the drop-down menu where it says **Map**. 

***
![alt](https://i.imgur.com/fug86DG.png)
***
![alt](https://i.imgur.com/GIkkjAy.png)
***                 

* Or Select your map Custom in the …v Drop down **Menu**

![alt](https://i.imgur.com/8Y59y9A.png)

* Press the Add button.

***
![alt](https://i.imgur.com/OFq6sk9.png)
***

* Then paste in your custom map here.

* It will use the last part of the URL from the sbox website URL, replacing the `/` with a `.`

***
![alt](https://i.imgur.com/p8umaBT.png)
***
![alt](https://i.imgur.com/kJ4oXls.png)
***

* You will need to make a prefab for all the fittings inside this S&box Editor and then upload it to the map edit section.

***
![alt](https://i.imgur.com/6UC2adP.png)





## #4 **Authorization Token**

Generate Your Authorization Token

* On the right-hand side of the server status page, you will see a section labeled **Actions**.
Click the Refresh icon ↻  labeled **Regenerate Token**.

***
![alt](https://i.imgur.com/OSVSSGr.png)
***

* After the token is regenerated, click it to copy it to your clipboard.

* _You will also need the following launch command:_
```
./sbox-server.exe +game dxura.rp +authorize TOKEN
```

* Replace **TOKEN** with the token you copied.

Game Directory
* Open the **Game Directory**
* Now navigate to your s&box installation folder.

* The default location is usually:
```
C:\Program Files (x86)\Steam\steamapps\common\sbox
```

_**Windows 10**_
* Hold Shift + Right-click inside the folder

* Click Open **PowerShell window** here
***
![alt](https://i.imgur.com/kwuqEPY.png)

_**Windows 11**_
**Opening the Terminal**
Right-click the folder

* Click **Open in Terminal**

***
![alt](https://i.imgur.com/w4PqDtG.png)


## #5 **Starting the Server**


* Once the powershell or terminal opens, 
paste the **launch command**:
```
./sbox-server.exe +game dxura.rp +authorize TOKEN
```

* Replace _**TOKEN**_ with the token you copied earlier.
* Press Enter and the server should begin loading.

***
![alt](https://i.imgur.com/ry7efuf.png)


Creating an Auto-Restart Script

* To make sure your server automatically restarts when it stops or crashes, you should create a restart loop.
Create the Batch File
* Open Notepad Paste the following code:

```
@echo off
title sbox-server - dxura.rp
color 0A

:start
echo [%date% %time%] Starting sbox-server...
echo ----------------------------------------

"C:\Program Files (x86)\Steam\steamapps\common\sbox\sbox-server.exe" +game dxura.rp +authorize wX0HXMZ01kY3RD2T0qRVB58winJs4xCifILRQapQD20Q7Ajh5gXcBRhA7Q9LZSL1

echo.
echo [%date% %time%] Server stopped or crashed.
echo Restarting in 5 seconds... (Press CTRL+C to cancel)
echo.
timeout /t 5 /nobreak
goto start
```


* Save the file as:
**start-server.bat**
* Make sure the file type is set to All Files, not .txt.
 

## #6 **Edit the Server Path**


* You will need to change:
`C:\sbox\sbox-server.exe`
to the correct location of your **s&box server executable**

* Example:
`C:\Program Files (x86)\Steam\steamapps\common\sbox\sbox-server.exe`
* Also replace Token with your authorization token.


## #7 **Running the Server**
***
* Simply double-click:

**start-server.bat**
* This will start the server and automatically restart if it stops or crashes.

## 8. Running the Server with Docker (Linux)

An official Docker image is available to run a DXRP server on Linux with automatic updates via SteamCMD.

**Image:** `dxura/sbox:latest`

### DXRP

```bash
docker run -d --restart unless-stopped dxura/sbox:latest +game dxura.rp +authorize <TOKEN>
```

Replace `<TOKEN>` with the authorization token generated in [step 4](#4-authorization-token).

The `--restart unless-stopped` flag ensures the container automatically restarts if it stops or crashes, equivalent to the batch script in [step 5](#5-starting-the-server).

Any standard s&box dedicated server arguments can be appended at the end.  
See the [official documentation](https://sbox.game/dev/doc/systems/networking-multiplayer/dedicated-servers/) for the full list.


***
Your DXRP community server should now be running.
***

