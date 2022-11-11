# Introduction

The software is regularly adapted and extended. An update mechanism is provided to install the latest bug fixes and enhancements on your device. Updates can be obtained via the internet or an SD card. To update via the internet, you need a SD card to cache the downloads. The SD card should have at least 20 MB of free memory.

> See also [Network](Manual-Configuration-network) and [Network connection](Manual-Network-connection)

> See also [SD cards](APPENDIX-SD-cards) in the appendix for memory card properties and preparation.

> **We strongly recommend that you always install the latest updates.** 

> The update can take between a few minutes and half an hour, depending on its scope. Updates that take more than a few minutes will be identified with a [Versions](Versions) note.

> The update recognizes which version it can update to based on the current version. If you have not updated for a long time, there might be several updates pending. In this case, you will have to repeat the update process. You will find all updates listed under [Versions](Versions). 

## How do you find out about a new update?
* You can check yourself via **Korrostop**. 
* If there are new versions, this will be indicated by a sticker when exchanging the **E.KO IONISER**. 
* On the [**easymetal**](https://www.easymetal.com/en.html) and on [GitHub](https://github.com/easymetal/Korrostop4.0-EN/) under [Versions](Versions).
* Of course, your **retailer** will also be informed about new updates.

## How an update works

There are 2 possibilities:

### Via the internet
* Insert SD card for cache storage
* Establish a network connection (internet or local network - via your in-house IT) 
  * Configure STA/LAN to connect to the update server
* Then download the data to the SD card and install it
* Install
* The data is automatically deleted from the SD card after the update.  
* System reboots 2 times

### Via SD card without internet

* Prepare SD card 
  * Partition / format SD card
  * Download update from the internet, unzip and copy to the SD card
* The **Korrostop** must not be connected to other devices via USB during the update process.
* Install
* The data is automatically deleted from the SD card after the update.  
* System reboots 2 times

# User guidance

## Starting situation

![Picture](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2010%20-%20github.png)
* 1 - Previous screen
* 2 - Setting for a company specific update server and WEB path. (Only after coordination and provision by your in-house IT)
* 3 - Save the above settings
* 4 - Information about the currently installed version
* 5 - Start search for updates on the SD card and the internet.

## Updates are found

After selecting '5 - Start search for updates on SD card and internet', the following appears:

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgUpdate1_small.jpg)
* 1 - Previous screen
* 2 - No update on SD card
* 3 - Version SYS202002 available for download on the internet
* 4 - Start download

After '4 - Start Download', the following appears - Please wait until the download is complete.

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgUpdateA_small.jpg)

## Download of data completed

Now the system is ready for installation:

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgUpdate2_small.jpg)
* 1 - The update on the SD card is SYS202005
* 2 - The update on the internet is SYS202005
* 3 - Start installation

After '3 - Start installation', the following screen appears (similar to the boot screen, but with different information):

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgUpdate3_small.jpg)

The regular boot screen follows.
### The installation is now complete!

## The installation is now complete!

This is what the screen will look like if there is no update on the SD card and no internet connection:

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/pgUpdate_small.jpg)
* 1 - Information that an SD card update is not available
* 2 - Information that a update server is not available 
* 3 - Further information ...

In this way, various issues are displayed.