# Software versions

Version|Released|Brief information|From version
-|-|-|-
SYS412005|29.06.2020|Hotfix|SYS412004
SYS412004|02.06.2020|Hotfix|SYS412003
SYS412003|24.04.2020|Update version|SYS412002
SYS412002|28.01.2020|First released version|SYS412001
SYS412001|23.12.2019|Initial version - has not yet been released|\-\-\-

# Documentation versions

Version|Released|Changes
-|-|-
1.0 |25.01.2020|First published version

# Information on the structure of the version number
There are 4 different parts, which are versioned independently of each other:
### 1. The device as a whole or the hardware
The current version is **4.0**, therefore also called _**Korrostop4.0**_. This version number is rarely changed, and only when the hardware itself is changed. If this is the case, Korrostop4.0 cannot be updated - a new device must be purchased.

### 2. The software
The software version number begins with **SYS** which stands for System. The current version is **SYS412002**. **SYS** is followed by the main version number (currently 4.1), i.e. **41** (This number is independent of the hardware version). Then, the two-digit year, i.e. **20**. The last two digits indicate the consecutive version in the year, i.e. **02**.

### 3. The screen structure
The screen is abbreviated in the versioning by **HMI** (for **H**uman **M**achine **I**nterface). The current version is **HMI202001**. **2020** stands for the date of origin in the year 2020. **01** stands for the first version in this year. An update is possible and is carried out automatically during a software update. Such an update takes 20 to 30 minutes longer than an update without screen software.

### 4. The dokumentation
The documentation has only one major and one minor version number. The current version is **1.0**, and we reserve the right not to version minor changes such as typos or wording for easier understanding, because **GitHub** itself makes all changes transparent.

---

## Details for SYS412005
Solved issue: Flow sensor has been calibrated.    
**Duration**: Several minutes depending on your internet connection.

[Back](#all-versions)

---

## Details for SYS412004
Solved issue: At some devices the Screen freezes after several hours.    
**Duration**: Several minutes depending on your internet connection.

[Back](#all-versions)

---

## Details for SYS412003
Solved issues:
1. **General:**
    1. Start problems of network, WEB Server and SNTP Client was solved. At some devices NET/WEB services didn’t start. We adapted the start function.
    1. The device name has to be changed because of problems with some WLAN router. Now only letters, digits and the minus sing are allowed. 
The standard device name has a minus sing instead of an under bar.
Existing device names will be changed automatically. An input validation was added.
    1. The larger/smaller display for the guide values was corrected on various screens. This was changed.
    1. When History was selected as start screen, sometimes no history was displayed.  
    1. Standalone mode: Date and time can now be changed over the GUI as local time (formally UTC was expected)
    1. Now date and time can’t be changed if SNTP Client (= Internet Date Time Service) is active.
    1. Hardware Factory Reset is a new feature. Pressing then Key `K10.3 - Taster für Service Personal` for 10 Seconds will reset the configuration to factory defaults and restart the device. 
    1. At the Setup Screen, 'Language', 'Restart', 'Internals' and 'Info Calibrate' can be selected without login.
    1. The network configuration was changed. WiFi will be switched off, if 'KS40DEMO' is configured. The Console is now activated as default.
1. **Technical changes:**
    1. The internal process for the system time was improved. Interaction between real time clock, internet time synchronisation and the system time is changed.
    1. SD Card handling is improved  (internal technical changes). 
    1. LOG Format for SD CARD’s is changed. Infos for PLC1, PL2 are added. An End Off Record Marker (EOR) terminates the line.
    1. Some memory leaks are closed (EVAL Command, …).
1. **Language:**
    1. At the Login Screen some labels were in German language. This labels are translated to English.
    1. The four main screens are now available in German, English, French and Italy.
    1. Default language is now English (on demand other languages can be configured at the factory process).
1. **WEB Site:**
    1. Layout of WEB Site was adapted to the internal screen layout. A Start page and about page are added.
    1. The pages now have a footer with info’s about the PLC states and the configured E.KO IONISER.
    1. The Flow Information and blinking was added at the WEB pages.
    1. The pages are now optimized for mobile devices.
    1. Now user defined webpages are possible.
    1. WebClip Icon for iPhone ("apple-touch-icon.png") and icon Browsers ("favicon.ico") are added.
    1. Cross Site using for REST services and SVG Images is now possible Response Header `Access-Control-Allow-Origin: *`, `Access-Control-Expose-Headers: *`, `KS40V: SYS412003` and `KS40DIP:... )`. were added.  Now you can use these items in your own WEB Site. Because of the architecture of the System, there is no security issue.
1. **REST Interfaces:**
    1. The SVG Images were improved. You can customize these images over URL parameter and use it in your own project.
    1. SVG images are available even if WEB Server is switched off. This is important for automatization.
1. **Console:**
    1. Console Command REST is new for automatization.
    1. Console Command CMD is new. You can use it for batch file execution with tracing.
    1. Console Command NET is new. Info’s about the network are provided.
    1. Problem long Console Prompt is solved.
    1. Console is  improved: Drive letters, Prompt, are added. File operation for SD Card and internal drive are the same, unused commands are removed, Colors are used and the Console is password protected.
    1. Switching off the Console is now implemented.

**Time for updates**: Several minutes depending on your internet connection.


[Back](#all-versions)

---

## Details for SYS412002
First released version. Also see [All features](All-features).     
**Duration**: Usually less than 3 minutes - depending on the speed of your internet connection.

[Back](#all-versions)

---

## Details for SYS412001
Preliminary version for documentation. This version has not been released.

[Back](#all-versions)