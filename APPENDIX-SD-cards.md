# Intended use
## Logging
At regular intervals, all measurement data is written to the SD card for possible evaluation or passed on via data link over the network.

## Updates
You need an SD card for updates. The files from the internet are stored on this card and will be deleted after a successful update.

## Individual web pages
The user can also provide custom pages for the integrated WEB server. These are stored on the SD card.
> currently not possible

# Support cards
* **SDSC** **Micro** SD cards
* Transfer rate: 80 MHz
* Data-bus modes: 1-bit,
* Protocols: SDIO
* Maximum size: up to 128 GB (maximum 4G)

> The user can also provide custom pages for the integrated WEB server. These are stored on the SD card. 

# Addressing the SD card
## About Korrostop4.0
* It is possible to view the directory of files
* Writing log data
* Internally, the SD card is used as a cache during the update
* **Korrostop4.0** uses only one data line for data transmission. The speed is therefore reduced.

> Data necessary for operation is not stored on the SD card. For security reasons, the system has its own permanent memory.

## Via a computer or card reader
* The card to be used by Korrostop4.0 must be prepared outside of Korrostop4.0. See the following texts.
* The evaluation of the log data can be done outside of **Korrostop4.0**.

# Partitions and formatting
## Requirements for successful operation in  **Korrostop4.0**
* Regardless of the card capacity, only a maximum of 4 GB can be accessed by **Korrostop4.0**
* Cards that are larger must be “partitioned”
* Only one partition per card is supported
* Only the FAT file format is supported (not FAT32, not NTFS or others)
* Up to 512 files on one card are supported
* Subdirectories are not supported
* A single file can be a maximum of 2 GB in size

## Measures to achieve preconditions
* For cards larger than 4 GB or cards with several partitions (recognizable by several drive letters), the partitions must be deleted and a single partition with a maximum of 4 GB must be created
* One partition must be formatted with FAT (standard sector size, fast formatting possible)
* SD cards tend to become defective. SD cards should therefore not be used for long-term data storage.
* If cards are "defective", they may be "repaired" on a computer
* Computers usually have only one standard card slot which micro SD cards do not fit in to. For this purpose, SD card adapters are available from specialist retailers.
* It is recommended to store SD cards in reserve. (E.g. in K11 cover for storage compartment)

### Options for initialization
* Almost all current operating systems have tools to partition and format SD cards.  Please read the manual of your computer / operating system.
* There is a variety of free and paid tools available to simplify or improve the process. 
* Ready-made formats are offered in specialist shops.
* These actions are currently not supported by **Korrostop4.0**.

# Compatible cards / or their providers
> In principle, cards from all manufacturers should work (provided they conform to the specification). Manufacturers' specifications are not always fully complied with. We have therefore tested some cards:

* Various cards from SanDisk: No problems found.
* Various cards from Kingston: No problems found.
* Various cards from Transcend microSDHC Class 10: No problems found.

![Picture](https://github.com/easymetal/Korrostop4.0-EN/blob/master/Images/SD-Karten_small.jpg)